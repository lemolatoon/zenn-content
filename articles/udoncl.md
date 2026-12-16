---
title: "VRChat向けにコンパイルするOpenCL / ONNX / Tritonコンパイラとランタイムを作っている話"
emoji: "🍜"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["VRChat", "LLVM", "MLIR", "OpenCL", "ONNX", "Triton"]
published: false
---
## はじめに
VRChatとは、3Dの世界に自分が3Dのアバターを纏って探検したり、あるいは複数人で集まってワールドで遊んだり、単に雑談したりして楽しめるゲームである。3DなのでGPUを使ってたくさん描画が走る。

OpenCLとはCPUとGPUなど、異なる計算機を組み合わせて計算をしたいときのフレームワークです。GPUなどのアクセラレータは並列計算が得意なことが多いので、並列計算をGPUにオフロードして計算してCPU側に計算結果を持ってくるなどがでる。
NVIDIAのCUDAとかなり似ているがNVIDIA専用なCUDAとは違い、OpenCLは共通規格となっていて、
NVIDIAは[NVIDIA OpenCL](https://developer.nvidia.com/opencl)を、AMDは[ROCm OpenCL Runtime](https://rocm.docs.amd.com/projects/install-on-linux/en/docs-7.2.3/reference/package-manager-integration.html)を、Intelは[Intel OpenCL Runtime](https://www.intel.com/content/www/us/en/developer/tools/opencl/run.html)実装しているなど、各社が自社アクセラレータ向けにランタイムやSDKを公開している。

VRChatでは、ユーザがUnity上でワールドを作りアップロードすることができる。ユーザがそのままアップロードしたC#コードがワールドに入ったユーザ全員がそのまま実行するのは危険すぎるので、C#(のsubset？)がUdonAssemblyというバイトコードに変換され、[UdonVM](https://creators.vrchat.com/worlds/udon/vm-and-assembly/)というJVM的な実行環境で実行されるようになっている。
ワールド制作の際にはUnity側の機能がUdonVM経由で公開されていて、その中ひとつとして[Graphics.Blit](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Graphics.Blit.html)が[VRCGraphics.Blit](https://creators.vrchat.com/worlds/udon/vrc-graphics/)として公開されているものがある。
VRCGraphics.Blitでは、入力テクスチャをShaderを使って出力テクスチャにピクセルごとに座標などの情報といっしょに色のmappingを行うことができます。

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

これは実質的に、ピクセル数分の並列計算をGPUでできるということができます。

今回はUdonVMと`VRCGraphics.Blit`をターゲットにして、VRChatのUdonVM向けOpenCLランタイムであるUdonCLを構築した。具体的にはCで書いたCPU側コードと、Cで書いたGPU側のカーネルコードをそれぞれUdonAssemblyとHLSLのフラグメントシェーダーへ変換するコンパイラを開発した。
OpenCLのメモリ割当は`RenderTexture`割当へ、カーネルの計算は`VRCGraphics.Blit`へ、CPU、GPU間のデータコピーは`SetPixels32`と[AsyncGPUReadback](https://creators.vrchat.com/worlds/udon/vrc-graphics/asyncgpureadback/)を使う。
