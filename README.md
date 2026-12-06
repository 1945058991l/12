# nt35590 面板驱动云端编译包

为 Lenovo TB-7703N (msm8916, nt35590 720p 屏) 编译带正确面板驱动的 postmarketOS boot.img。

## 这是什么

从原厂 boot.img 的 QCDT 里提取 nt35590 面板参数，用官方生成器
`linux-mdss-dsi-panel-driver-generator` 生成主线 DRM 驱动，编进
`msm8916-mainline/linux v6.12.1-msm8916` 内核，重打包成 boot.img。

之前所有"花屏"的根因：拿别人的屏驱动硬套 nt35590。这个包里有对症的驱动。

## 文件说明

- `.github/workflows/build.yml` — GitHub Actions 自动化编译流程
- `panel-lenovo-nt35590.c` — 生成的 nt35590 驱动（含完整 4207 字节 init 序列）
- `pmos_config.aarch64` — postmarketOS msm8916 内核配置
- `nt35590_dtb.bin` — 改过 compatible (`lenovo,nt35590`) 的设备树
- `ramdisk.gz` — 原 postmarketOS ramdisk（含 msm.ko 等模块）
- `apply_patch.sh` — 把驱动注入内核源码树的脚本
- `repack_bootimg.py` — 重打包 boot.img 的脚本

## 使用步骤

1. 在 GitHub 创建一个**空仓库**（public 或 private 都行）。
2. 把本目录**所有文件**（包括 `.github` 隐藏目录）上传到仓库根目录。
   - 用网页上传时 `.github` 目录可能不显示，建议用 git：
     ```
     cd 本目录
     git init
     git add -A
     git commit -m "nt35590 build"
     git remote add origin https://github.com/你的用户名/仓库名.git
     git push -u origin main
     ```
3. 推送后 Actions 会自动触发（也可在 Actions 标签页手动点 "Run workflow"）。
4. 等待编译完成（约 10-20 分钟），在 Artifacts 下载 `boot_nt35590`。
5. 解压得到 `boot_nt35590.img`。

## 刷入（在 lk2nd fastboot 会话里）

```
fastboot boot boot_nt35590.img      # 先临时引导测试，不写分区
```

如果屏幕正常点亮（不花屏），再考虑永久写入。

## 注意

- 编译用 Ubuntu + aarch64-linux-gnu 交叉编译器，产生的内核 ABI 与原 pmOS 镜像一致
  （版本同为 6.12.1-msm8916，配置相同，驱动 built-in）。
- ramdisk 里的 msm.ko 等模块版本与新内核匹配（同一 config 编译）。
- 这是实验性构建，先 `fastboot boot` 临时测试，不要直接刷 boot 分区。
