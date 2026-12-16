---
title: "VRChat向けにコンパイルするOpenCL / ONNX / Tritonコンパイラとランタイムを作っている話"
emoji: "🍜"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["VRChat", "MLIR", "OpenCL", "ONNX", "Triton"]
published: false
---

この記事は、[KCS アドベントカレンダー](https://qiita.com/advent-calendar/2026/kcs) 17 日目の記事です。

[16 日目](https://qiita.com/kallua-r/items/43b8e051875b6dbe6db2)・18 日目


## はじめに
VRChatとは、3Dの世界に自分が3Dのアバターを纏って探検したり、あるいは複数人で集まってワールドで遊んだり、単に雑談したりして楽しめるゲームである。3DなのでGPUを使ってたくさん描画が走る。

OpenCLとはCPUとGPUなど、異なる計算機を組み合わせて計算をしたいときのフレームワークである。GPUなどのアクセラレータは並列計算が得意なことが多いので、並列計算をGPUにオフロードして計算してCPU側に計算結果を持ってくるなどができる。NVIDIAのCUDAとかなり似ているがNVIDIA専用なCUDAとは違い、OpenCLは共通規格となっていて、NVIDIAは[NVIDIA OpenCL](https://developer.nvidia.com/opencl)を、AMDは[ROCm OpenCL Runtime](https://rocm.docs.amd.com/projects/install-on-linux/en/docs-7.2.3/reference/package-manager-integration.html)を、Intelは[Intel OpenCL Runtime](https://www.intel.com/content/www/us/en/developer/tools/opencl/run.html)実装しているなど、各社が自社アクセラレータ向けにランタイムやSDKを公開している。

VRChatでは、ユーザがUnity上でワールドを作りアップロードすることができる。アップロードされたC#コードがユーザ全員のPC上でそのまま実行されるのは危険すぎるので、C#(のsubset？)がUdonAssemblyというバイトコードに変換され、[UdonVM](https://creators.vrchat.com/worlds/udon/vm-and-assembly/)というJVM的な実行環境で実行されるようになっている。
ワールド制作の際にはUnity側の機能がUdonVM経由で公開されていて、その中のひとつとして[Graphics.Blit](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Graphics.Blit.html)由来の[VRCGraphics.Blit](https://creators.vrchat.com/worlds/udon/vrc-graphics/)がある。`VRCGraphics.Blit`では、入力テクスチャの各ピクセルの色を入力としてShader経由で出力テクスチャにmappingを行うことができる。このときの計算にはそのピクセルの座標の情報なども使える。

```hlsl:shaderの例
float4 frag(v2f_img i) : SV_Target
{
    // 入力テクスチャを UV 座標でサンプリング
    float4 color = tex2D(_MainTex, i.uv);
    float gray = (color.r + color.g + color.b) / 3.0;

    // 出力先のピクセル座標から、どのタイルに属するかを求める
    int2 pixel = int2(i.pos.xy);
    int2 tile = pixel / 16;

    // タイルの座標に応じて、交互に暗くする
    float brightness = ((tile.x + tile.y) % 2 == 0) ? 1.0 : 0.5;
    float result = gray * brightness;

    return float4(result, result, result, color.a);
}
```

これは実質的に、ピクセル数分の並列計算をGPUでできるということになる。

今回はUdonVMと`VRCGraphics.Blit`をターゲットにして、VRChatのUdonVM向けOpenCLランタイムであるUdonCLを構築した。具体的にはCで書いたCPU側コードと、Cで書いたGPU側のカーネルコードをそれぞれUdonAssemblyとHLSLのフラグメントシェーダーへ変換するコンパイラを開発した。
OpenCLのメモリ割当は`RenderTexture`割当を、カーネルの計算は`VRCGraphics.Blit`を、CPU、GPU間のデータコピーは`SetPixels32`と[AsyncGPUReadback](https://creators.vrchat.com/worlds/udon/vrc-graphics/asyncgpureadback/)を使う。

またOpenCLが動く仕組みができれば、汎用GPUカーネルが書ける[^gpu-kernel]ことになる。これは実際にはコンパイラ内部の中間表現として存在することになるので、これをターゲットにAIモデルをコンパイルすることもできる。UdonCLでは、[ONNX](https://onnx.ai/)と[Triton](https://github.com/triton-lang/triton)のloweringも用意している。

リポジトリは公開している。
https://github.com/lemolatoon/udoncl/tree/master

[^gpu-kernel]: Gatherなどは実は大変だけど...

## デモ
難しい話をする前に実際に動いているところを見せておく。ワールド自体は以下から試すことができる。
https://vrchat.com/home/launch?worldId=wrld_a6ab0a99-f0af-403a-b2d3-337549cfc5c7

この動画は1.2BのLLMモデルである[LFM2.5-1.2B-JP-202606](https://huggingface.co/LiquidAI/LFM2.5-1.2B-JP-202606)と画像生成AIの[StableDiffusion 1.5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5)がVRChatのワールド内で動いてるものである。Stable Diffusionの方が遥かに重く、画像をゆっくり生成している間にLLMとのデモもしている。
https://x.com/lemolatoon/status/2129906406057034093

## コンパイラを作るためのフレームワークMLIR
コンパイラを作るにはテンプレっぽいコードをたくさん書かなければいけないことがある。たとえば、中間表現を定義したり、その中間表現を変形する最適化パスを書いたりするときに必要になる。そこで、[MLIR](https://mlir.llvm.org/)を使うことで、中間表現を定義するための便利なDSL[^dsl]が使えたり、パスを書くための便利なクラス([Rewriter](https://mlir.llvm.org/docs/PatternRewriter/)など)が使えたり、他の人が定義した中間表現を使えたりする。今回はCのフロントエンド[^frontend]であるClangを使ってLLVM IRにまず変換している。MLIRは[LLVM](https://github.com/llvm/llvm-project)の一部なので、LLVMもMLIRの言葉で定義されている。そのため、Clangが変換したLLVM IRを独自の中間表現に変換したりする部分はMLIRのフレームワークの上で記述することができる。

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
ONNXには[行列演算(MatMul)](https://onnx.ai/onnx/operators/onnx__MatMul.html)や、[畳み込み(Conv)](https://onnx.ai/onnx/operators/onnx__Conv.html)や、[テンソルの結合(Concat)](https://onnx.ai/onnx/operators/onnx__Concat.html)などの計算ノードがあり、それぞれのつながりでAIモデル全体が表現される。UdonCLのONNX CompilerとRuntimeであるUdonONNXでは、各計算グラフが1. すでにあるライブラリ(UdonBLAS、UdonDNN)への呼び出しか、2. Device IRへの直接のloweringのどちらかに変換される。

Host側では、`udononnxCreateSession`で初期化をし、`udononnxBindInput`や`udononnxBindOutput`でUdonCLのデバイスメモリをONNXのテンソルと紐づけ、`udononnxRun`でUdonCLのコマンドキューに実行を積む。

例えばMNISTのONNXなら以下のようなHostコードを書くと、ONNXを使えるイメージである。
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

UdonCLでは、CMakeを使ってUdonAssemblyやShaderへのコンパイルを行う。Unityへのimportは成果物のディレクトリを指定して、Editor拡張のUIから選ぶと、`UDONCL_EXPORT`で指定した関数を持つ`UdonBehavior`のprefabが生成される。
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
他にもデバイス側のコード(`.cl`)を追加するための`udoncl_add_device_library`や、tritonカーネルをPythonの`@triton.jit`から追加する`udoncl_add_triton_library`や、LLMや画像生成AIのためのトークナイザを生成する`udontokenizers_add_huggingface_model`がある。

## UdonCLにおける非同期処理
VRChat環境に特殊な要因として、1フレームで行うことは短くしなくてはならないというものがある。UnityやVRChatのUdonでは、毎フレーム`Update()`という関数が呼ばれ、そのフレームで行う処理を記述することになる。GPUでの計算は長くかかることもあるので、同期的な関数呼び出しでは困ってしまう。実際VRChatでは`Update()`の実行に10秒以上かかると動作を停止してしまう。もっとも、そんなに時間のかかる計算をしていたら重すぎてユーザ体験もおしまいになってしまう。（たぶん）

UdonCLでは、Cの関数中に中断可能なポイント、特にGPUの計算を待つところをresume可能なポイントとして、まずは[async方言](https://mlir.llvm.org/docs/Dialects/AsyncDialect/)を使って表す。async方言は非同期な実行を表すのに使える中間表現である。

```mlir:vrc方言による表現
%1 = vrc.dispatch %0(%arg0, %arg1) {argument_kinds = ["buffer", "buffer"], global_offset = array<i32: 0, 0, 0>, global_size = array<i32: 4, 1, 1>, kernel_id = 1 : i32, local_size = array<i32: 1, 1, 1>, resource_accesses = ["read", "write"]} : (!vrc.dispatch_desc, !vrc.buffer, !vrc.buffer) -> !vrc.event
%2 = vrc.await %1 : (!vrc.event) -> i32
%3 = vrc.buffer_readback %arg1, %c0_i32, %c16_i32, %arg2 : (!vrc.buffer, i32, i32, i32) -> !vrc.event
%4 = vrc.await %3 : (!vrc.event) -> i32
```
まずはvrc方言による表現をasync方言を使って表す。
```mlir:async方言による表現
%14 = vrc.event_as_async %13 {vrc.cooperative_checkpoint, vrc.device_work_budget_checkpoint} : (!vrc.event) -> !async.value<i32>
%15 = await %14 : !async.value<i32>

// 実際の読み戻し。%18 が読み戻しの完了イベント。
%18 = vrc.buffer_readback %arg1, %c0_i32, %c16_i32, %arg2 : (!vrc.buffer, i32, i32, i32) -> !vrc.event
%19 = vrc.event_as_async %18 : (!vrc.event) -> !async.value<i32>
%20 = await %19 : !async.value<i32>
```
このasync方言を[--async-func-to-async-runtime](https://mlir.llvm.org/doxygen/AsyncToAsyncRuntime_8cpp.html)というMLIR標準に備わったパスを使って、awaitの位置をBasic Blockで区切り、再開先のBBが分かる形に変換する。その後独自パスによって、resumeしたときの再開先を指定する関数を生成する。

たとえば以下のようなものを
```mlir
func.func private @start_second() -> !vrc.event
func.func private @after_readback()

async.func @run(%first: !vrc.event) -> !async.token {
  %a = vrc.event_as_async %first : (!vrc.event) -> !async.value<i32>
  %status_a = await %a : !async.value<i32>
  %second = func.call @start_second() : () -> !vrc.event
  %b = vrc.event_as_async %second : (!vrc.event) -> !async.value<i32>
  %status_b = await %b : !async.value<i32>
  func.call @after_readback() : () -> ()
  return
}
```
以下のように変換する。
```mlir
func.func private @start_second() -> !vrc.event
func.func private @after_readback()

func.func @run(%first: !vrc.event) attributes {vrc.async_frame_id = 1 : i32} {
  "udonhl.async_bind_event"(%first) <{object_id = 3 : i32}> : (!vrc.event) -> ()
  return
^resume1:
  "udonhl.async_resume_point"() <{frame_id = 1 : i32, resume_pc = 1 : i32}> : () -> ()
  %second = func.call @start_second() : () -> !vrc.event
  "udonhl.async_bind_event"(%second) <{object_id = 4 : i32}> : (!vrc.event) -> ()
  return
^resume2:
  "udonhl.async_resume_point"() <{frame_id = 1 : i32, resume_pc = 2 : i32}> : () -> ()
  func.call @after_readback() : () -> ()
  return
}

func.func @__udoncl_async_complete(%object_id: i32, %status: i32) attributes {
  vrc.compiler_async_completion, vrc.udon_event = "__udoncl_async_complete"
} {
  cf.switch %object_id : i32, [default: ^done, 3: ^object3, 4: ^object4]
^object3:
  "udonhl.async_enter"() <{frame_id = 1 : i32, resume_pc = 1 : i32}> : () -> ()
  return
^object4:
  "udonhl.async_enter"() <{frame_id = 1 : i32, resume_pc = 2 : i32}> : () -> ()
  return
^done:
  return
}
```
各再開ポイントにIDを振り、await時にそのIDを変数に保存しておく。(`udonhl.async_resume_point`)Udonでは、非同期はcallbackで表現されるので、そのcallbackから`__udoncl_async_complete`をそのID付きで実行し、対応する`udonhl.async_enter`を実行する。`udonhl.async_enter`は最終的にはUdonAssemblyのJUMPに変換される。[^real-async-lowering]

Udon上で非同期実行が実際には何にmappingされるのかというと、`VRCGraphics.Blit`に対する`VRCAsyncGPUReadback.Request`とその完了を通知する`OnAsyncGpuReadbackComplete`である。

[^real-async-lowering]: 実際にはawaitをまたぐ変数の保存などもやっている。async loweringの実際の様子を見たい場合は`udoncl-opt .\build\udoncl\tools\vrc-opt\udoncl-opt.exe --vrc-lower-host-to-async .\tests\lit\VRCToUdonHL\host-async-pipeline.mlir -o async.mlir`と`.\build\udoncl\tools\vrc-opt\udoncl-opt.exe --async-func-to-async-runtime --vrc-prepare-udon-async-runtime --vrc-lower-udon-async-runtime async.mlir -o udonhl.mlir`を実行して比較すれば見ることができる。

## おわりに
今回は最近作っていたVRChat向けのOpenCLとMLランタイム&コンパイラであるUdonCLを紹介した。ずっとMLIRを使って面白いものを作りたいという気持ちはあって、[unkernel](https://github.com/pithings/unkernel)などの流れでVRChatのUdonをターゲットになにかおもしろいものを走らせられないかを考えた結果UdonCLを作ることになった。UdonCLはGPUでコードを走らせるという用途が主ではあるが、単純にCで書いた(もっと言えばLLVM IRを経由するすべての言語)をVRChatで動かすという使い方もある。まだまだおもしろいものが作れそうな予感だけはしているので、なにか思いついたらコメントなど大歓迎です。
興味を持った方はVRChatのフレンド申請も大歓迎です。言語処理系に興味ある方となかよくなりたい...!

ここまで読んでくださってありがとうございました。

