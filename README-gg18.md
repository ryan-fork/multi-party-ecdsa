
## 依赖

```bash
sudo apt install libssl-dev libgmp-dev
```

## 编译

```bash
cd multi-party-ecdsa
cargo build --release --examples
```

## 运行
运行服务端,用于通讯

```bash
# run server 在一个终端运行
./target/release/examples/gg18_sm_manager
```

## DKG
分布式密钥生成, 2-of-3的话需要3方一起运行

```bash
# run 2-of-3 clien 三个终端分别运行
./target/release/examples/gg18_keygen_client http://127.0.0.1:8000 keys.store.1

./target/release/examples/gg18_keygen_client http://127.0.0.1:8000 keys.store.2

./target/release/examples/gg18_keygen_client http://127.0.0.1:8000 keys.store.3
```

## Sign
分布式签名, 2-of-3的话需要其中2方一起运行

```bash
# run 2-of-3 clien 三个终端分别运行
./target/release/examples/gg18_sign_client http://127.0.0.1:8000 keys.store.1 "KZen Networks"

./target/release/examples/gg18_sign_client http://127.0.0.1:8000 keys.store.2 "KZen Networks"

./target/release/examples/gg18_sign_client http://127.0.0.1:8000 keys.store.3 "KZen Networks"
```

