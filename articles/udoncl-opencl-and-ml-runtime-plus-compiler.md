---
title: "VRChat向けにコンパイルするOpenCL / ONNX / Tritonコンパイラとランタイムを作っている話"
emoji: "🍜"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["VRChat", "MLIR", "OpenCL", "ONNX", "Triton"]
published: false
---
## はじめに
VRChatとは、3Dの世界に自分が3Dのアバターを纏って探検したり、あるいは複数人で集まってワールドで遊んだり、単に雑談したりして楽しめるゲームである。3DなのでGPUを使ってたくさん描画が走る。

OpenCLとはCPUとGPUなど、異なる計算機を組み合わせて計算をしたいときのフレームワークです。GPUなどのアクセラレータは並列計算が得意なことが多いので、並列計算をGPUにオフロードして計算してCPU側に計算結果を持ってくるなどがでる。NVIDIAのCUDAとかなり似ているがNVIDIA専用なCUDAとは違い、OpenCLは共通規格となっていて、NVIDIAは[NVIDIA OpenCL](https://developer.nvidia.com/opencl)を、AMDは[ROCm OpenCL Runtime](https://rocm.docs.amd.com/projects/install-on-linux/en/docs-7.2.3/reference/package-manager-integration.html)を、Intelは[Intel OpenCL Runtime](https://www.intel.com/content/www/us/en/developer/tools/opencl/run.html)実装しているなど、各社が自社アクセラレータ向けにランタイムやSDKを公開している。

VRChatでは、ユーザがUnity上でワールドを作りアップロードすることができる。ユーザがそのままアップロードしたC#コードがワールドに入ったユーザ全員がそのまま実行するのは危険すぎるので、C#(のsubset？)がUdonAssemblyというバイトコードに変換され、[UdonVM](https://creators.vrchat.com/worlds/udon/vm-and-assembly/)というJVM的な実行環境で実行されるようになっている。
ワールド制作の際にはUnity側の機能がUdonVM経由で公開されていて、その中ひとつとして[Graphics.Blit](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Graphics.Blit.html)が[VRCGraphics.Blit](https://creators.vrchat.com/worlds/udon/vrc-graphics/)として公開されているものがある。VRCGraphics.Blitでは、入力テクスチャをShaderを使って出力テクスチャにピクセルごとに座標などの情報といっしょに色のmappingを行うことができます。

```hlsl
float4 frag(v2f_img i) : SV_Target
{
    // 入力テクスチャから、現在の位置の値を取得
    float4 color = tex2D(_MainTex, i.uv);

    // 明るさを計算
    float gray = (color.r + color.g + color.b) / 3.0;

    // 出力先のピクセルに書き込む値を返す
    return float4(gray, gray, gray, color.a);
}
```

これは実質的に、ピクセル数分の並列計算をGPUでできるということが言える。

今回はUdonVMと`VRCGraphics.Blit`をターゲットにして、VRChatのUdonVM向けOpenCLランタイムであるUdonCLを構築した。具体的にはCで書いたCPU側コードと、Cで書いたGPU側のカーネルコードをそれぞれUdonAssemblyとHLSLのフラグメントシェーダーへ変換するコンパイラを開発した。
OpenCLのメモリ割当は`RenderTexture`割当へ、カーネルの計算は`VRCGraphics.Blit`へ、CPU、GPU間のデータコピーは`SetPixels32`と[AsyncGPUReadback](https://creators.vrchat.com/worlds/udon/vrc-graphics/asyncgpureadback/)を使う。

またOpenCLが動く仕組みができれば、汎用GPUカーネルが書ける[^gpu-kernel]ことになる。これは実際にはコンパイラ内部の中間表現として存在することになるので、これをターゲットにAIモデルをコンパイルすることもできる。UdonCLでは、[ONNX](https://onnx.ai/)と[Triton](https://github.com/triton-lang/triton)のloweringも用意している。
[^gpu-kernel]: Gatherなどは実は大変だけど...


## コンパイラを作るためのフレームワークMLIR
コンパイラを作るにはテンプレっぽいコードをたくさん書かなければいけないことがる、たとえば、中間表現を定義したり、その中間表現を変形する最適化パスを書いたりするときに必要になる。そこで、[MLIR](https://mlir.llvm.org/)を使うことで、中間表現を定義するための便利なDSL[^dsl]が使えたり、パスを書くための便利なクラス(Rewriter)が使えたり、他の人が定義した中間表現を使えたりする。今回はCのフロントエンド[^frontend]であるClangを使ってLLVM IRにまず変換している。MLIRは[LLVM](https://github.com/llvm/llvm-project)の一部なので、LLVMもMLIRの言葉で定義されている。そのため、Clangが変換が変換したLLVM IRを独自の中間表現に変換したりする部分はMLIRのフレームワークの上で記述することができる。

MLIRについては[3年前に記事にした](https://zenn.dev/lemolatoon3/articles/self-made-lang-run-on-gpu)ので気になる人は導入だけでも読んでみるといいかも。

[^dsl]: Domain Specific Language、特定の用途に特化した言語のこと。MLIRでは、中間表現を定義するためのDSLが用意されていて、そのDSLを使って中間表現を定義することで、MLIR上での中間表現やその命令のボイラープレートとなるC++が生成される。記述量がかなり減って便利。
[^frontend]: Webのフロントエンドではない。Compilerにおけるフロントエンドとは、言語をテキスト表現からパースして中間表現を構築する部分のことを言う。今回はClangをフロントエンドとして使っているので、C言語をLLVM IRに変換する部分がフロントエンド。

## UdonCLのアーキテクチャ
MLIRでは中間表現のことを方言(Dialect)と呼ぶ。
今回自分で定義した方言は以下の通り。
 - vrc方言: GPUとのやり取りを表す中間表現、GPUメモリ確保・転送やカーネル実行、待機など。
 - udonhl方言: Udonでの操作を表すハイレベル中間表現、メモリ操作(Udon変数のload/store)や関数呼び出し、非同期処理(後述)の記述を行う。
 - udonasm方言: UdonVMの命令と1:1に対応するIR。そのままUdonAssemblyへ変換できる。
 - vrcgpu方言: フラグメントシェーダに向けたIR。フラグメントシェーダ特有のテクスチャなどの情報を表現する。

MLIRの中間表現はそれぞれ同時に存在することができる。なので、ホストやデバイスそれぞれの普通の計算はMLIRが標準で備えている[arith方言](https://mlir.llvm.org/docs/Dialects/ArithOps/)や[scf方言](https://mlir.llvm.org/docs/Dialects/SCFDialect/)を用いて記述している。

```mermaid
graph TB
    subgraph Host
        C["C"] -->|"Clang"| HLLVMIR["LLVM IR"]
        HLLVMIR --> HLLVM["MLIR llvm 方言"]
        HLLVM --> HIR["MLIR func / arith / memref / vrc / udonhl 方言"]

        HIR -->|"同期経路"| UHL["MLIR udonhl などの方言"]
        HIR -->|"非同期経路"| ASYNC["MLIR async 方言"]
        ASYNC -->|"中断・再開を Udon 向けに変換"| UHL

        UHL --> UASM["MLIR udonasm 方言"]
        UASM --> UDON["Udon Assembly"]
    end

    ONNX["ONNX モデル"] --> ONNXIR["MLIR onnx 方言"]
    ONNXIR -->|"ランタイムや演算ライブラリの呼び出しを生成"| HIR

    subgraph Device
        CL["OpenCL C"] -->|"Clang"| DLLVMIR["LLVM IR"]
        DLLVMIR --> DLLVM["MLIR llvm 方言"]
        DLLVM -->|"カーネルを復元"| GPU["MLIR gpu / arith / memref / scf 方言"]

        TRITON["Triton（Python）"] --> TTIR["Triton IR（tt 方言）"]
        TTIR -->|"対応カーネルを変換"| GPU

        GPU --> VRCGPU["MLIR vrcgpu 方言"]
        VRCGPU -->|"フラグメントシェーダーを生成"| HLSL["HLSL"]
        VRCGPU -->|"Unity 用ラッパーを生成"| SHADERLAB["ShaderLab"]
    end

    ONNXIR -->|"一部の演算で Device カーネルを合成"| GPU
```

### UdonCLにおけるONNXのCompileとRuntime

ONNXは、AIモデルを記述するための共通規格だが、これをMLIRのフレームワークとして表現した[ONNX MLIR](https://github.com/onnx/onnx-mlir)というものがあるので、UdonCLではこれを使っている。
ONNXには[行列演算(MatMul)](https://onnx.ai/onnx/operators/onnx__MatMul.html)や、[畳み込み(Conv)](https://onnx.ai/onnx/operators/onnx__Conv.html)や、[テンソルの結合(Concat)](https://onnx.ai/onnx/operators/onnx__Concat.html)などの計算ノードがあり、それぞれのつながりでAIモデル全体が表現される。UdonCLのONNX CompilerとRuntimeである、UdonONNXでは、各計算グラフを1. すでにあるライブラリ(UdonBLAS、UdonDNN)への呼び出しか、2. Device IRへの直接のloweringのどちらかに変換される。

Host側では、`udononnxCreateSession`では初期化をし、`udononnxBindInput`や`udononnxBindOutput`でUdonCLのデバイスメモリをONNXのテンソルと紐づけ、`udononnxRun`でUdonCLのコマンドキューに実行を積む。

例えばMNISTのONNXなら以下のようなHostコードを書くと、ONNXを使えるイメージになる。
```c
#define CL_TARGET_OPENCL_VERSION 120
#include <CL/cl.h>
#include <stddef.h>
#include <stdint.h>
#include <udoncl/export.h>
#include <udononnxruntime.h>

UDONCL_PROGRAM("generic_onnx_mnist");

#define EXPECT_SUCCESS(expr) do { if ((expr) != 0) goto fail; } while (0)

UDONCL_PUBLIC(float) cl_mem image;
UDONCL_PUBLIC(float) cl_mem logits;

static cl_context context;
static cl_command_queue queue;
static udononnxSession_t *session;

UDONCL_EXPORT int dispose(void)
{
    if (session) udononnxReleaseSession(session);
    if (logits) clReleaseMemObject(logits);
    if (image) clReleaseMemObject(image);
    if (queue) clReleaseCommandQueue(queue);
    if (context) clReleaseContext(context);

    session = NULL;
    logits = NULL;
    image = NULL;
    queue = NULL;
    context = NULL;
    return 0;
}

UDONCL_EXPORT int initialize(void)
{
    const int64_t image_shape[] = {1, 1, 28, 28};
    const int64_t logits_shape[] = {1, 10};
    cl_platform_id platform;
    cl_device_id device;
    cl_int status;

    if (session) return 0;

    EXPECT_SUCCESS(clGetPlatformIDs(1, &platform, NULL));
    EXPECT_SUCCESS(clGetDeviceIDs(platform, CL_DEVICE_TYPE_GPU, 1, &device, NULL));

    context = clCreateContext(NULL, 1, &device, NULL, NULL, &status);
    EXPECT_SUCCESS(status);

    queue = clCreateCommandQueue(context, device, 0, &status);
    EXPECT_SUCCESS(status);

    image = clCreateBuffer(context, CL_MEM_READ_ONLY,
                           sizeof(float[784]), NULL, &status);
    EXPECT_SUCCESS(status);

    logits = clCreateBuffer(context, CL_MEM_WRITE_ONLY,
                            sizeof(float[10]), NULL, &status);
    EXPECT_SUCCESS(status);

    EXPECT_SUCCESS(udononnxCreateSession(context, queue, "mnist", &session));
    EXPECT_SUCCESS(udononnxBindInput(session, "image", image, 4, image_shape, NULL));
    EXPECT_SUCCESS(udononnxBindOutput(session, "logits", logits, 2, logits_shape, NULL));
    return 0;

fail:
    dispose();
    return -1;
}

UDONCL_EXPORT int run(void)
{
    if (!session) return -1;
    return udononnxRun(session);
}
```

UdonCLでは、CMakeを使ってUdonAssemblyやShaderへのコンパイルを行う。Unityへのimportは成果物のディレクトリを指定して、Editor拡張のUIを選ぶと、`UDONCL_EXPORT`で指定した関数を持つ`UdonBehavior`のprefabが生成される。
```cmake
cmake_minimum_required(VERSION 3.24)
project(udoncl_onnx_mnist LANGUAGES NONE)

find_package(UdonCL 0.1 CONFIG REQUIRED)
find_package(UdonBLAS 0.1 CONFIG REQUIRED)
find_package(UdonDNN 0.1 CONFIG REQUIRED)
find_package(UdonATen 0.1 CONFIG REQUIRED)
find_package(UdonONNXOperators 0.1 CONFIG REQUIRED)
find_package(UdonONNXRuntime 0.1 CONFIG REQUIRED)

udoncl_add_onnx_host_library(mnist_host
    MODEL mnist "${CMAKE_CURRENT_SOURCE_DIR}/mnist.onnx"
    DIMENSIONS batch=1
)
target_include_directories(mnist_host INTERFACE
    "${UdonBLAS_INCLUDE_DIRS}"
    "${UdonDNN_INCLUDE_DIRS}"
    "${UdonATen_INCLUDE_DIRS}"
)

udoncl_add_host_library(mnist_user_host host.c)
target_include_directories(mnist_user_host INTERFACE
    "${UdonONNXRuntime_INCLUDE_DIRS}"
)

udoncl_add_unity_library(onnx-mnist
    HOST_LIBRARIES
        mnist_host
        mnist_user_host
        UdonONNXRuntime::UdonONNXRuntime
        UdonDNN::OpenCLRuntime
    DEVICE_LIBRARIES
        UdonATen::Device
        UdonBLAS::Device
)
```
`udoncl_add_onnx_host_library`や`udoncl_add_host_library`で、ホスト側のターゲットを生成し、`udoncl_add_unity_library`に指定したものが最終的にArtifactとして生成される。ArtifactはUnityのEditor拡張が読み取れる形式になっている。リポジトリの[examples/onnx-mnist](https://github.com/lemolatoon/udoncl/tree/master/examples/onnx-mnist)がこれに近い例になっている。
他にもデバイス側のコード(.cl)を追加するための`udoncl_add_device_library`や、tritonカーネルをPythonの`@triton.jit`から追加する`udoncl_add_triton_library`や、LLMや画像生成AIのためのトークナイザを生成する`udontokenizers_add_huggingface_model`がある。

## UdonCLにおける非同期処理
VRChat環境に特殊な要因として、1フレームで行うことは短くしなくてはならないというものがある。UnityやVRChatのUdonでは、毎フレーム`Update()`という関数が呼ばれ、そのフレームで行う処理を記述することになる。GPUでの計算は長くかかることもあるので、同期的な関数呼び出しでは困ってしまう。実際VRChatでは`Update()`の実行に10秒以上かかると動作を停止してしまう。もっとも、そんなに時間のかかる計算をしていたら重すぎてユーザ体験もおしまいになってしまう。（たぶん）

UdonCLでは、Cの関数中に中断可能なポイント、特にGPUの計算を待つところをresume可能なポイントを`udonhl.async_resume_point`で表している。

## UdonCLの使い方の例、ONNXの場合

## デモ

## おわりに
