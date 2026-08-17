To test the Windows build without having a Windows VM, what worked for me was:

    sudo apt install gcc-mingw-w64-x86-64 binutils-mingw-w64-x86-64 mingw-w64-x86-64-dev
    rustup target add x86_64-pc-windows-gnu

Now you should be able to at least cross-build:

    cargo b --target x86_64-pc-windows-gnu

To actually run the tests, we need Wine, which I found was easiest to install from <https://winehq.org>. 

After installing the packages, you need to run `winecfg` and potentially fix the extremely small default screen resolution. 

You also want to tell Cargo (on Linux) how to run the tests, by putting this in `~/.cargo/config.toml`:

```toml
[target.x86_64-pc-windows-gnu]
runner = "wine"
```

Because cargo-mutants itself runs cargo (including just to find the source tree root), we also need to install cargo and rust inside of Wine.

I downloaded the Windows x86_64 installer from <https://win.rustup.rs/x86_64> and then ran it under Wine. The Curl options are apparently needed because Wine (stable) does not yet fully implement the Windows PKI keychain?

    WINEDEBUG=-all RUSTUP_USE_CURL=1 wine ~/Downloads/rustup-init.exe

After this you should be able to run Windows cargo-mutants on Linux!

    wine target/debug/cargo-mutants mutants -f copy_tree.rs

