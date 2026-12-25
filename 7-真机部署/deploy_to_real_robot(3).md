# 把 PC 上的 deploy 部署到真机（ARM 机器人）：操作与排错教程

适用场景：把 x86 PC 上改好的 C++ 控制器（`deploy`，含策略与配置）部署到 aarch64 机器人（如 Unitree G1 / Jetson），或换一台机器人、换一个策略重部署。本文把这一类问题里最容易踩的坑和解法集中到一起，**第四章是本次真机部署真实遇到的问题与解决过程**。

## 一条主线（先记住）

1. **传源码 + 配置 + 策略，不要指望直接传 PC 编译好的可执行文件**
2. **到机器人上按 ARM 重新编译**（架构不同，二进制不能通用）
3. **用正确的网卡参数启动**（不是裸跑 `./g1_ctrl`）

---

## 二、标准流程（按顺序照做）

设 `S=~/sim2sim`（本机），机器人用户 `unitree`、地址 `192.168.123.164`。

### 第 0 步：免交互登录（本机没有 sshpass 时）

```bash
cat > /tmp/askpass.sh <<'EOF'
#!/bin/bash
echo 123          # 换成机器人密码
EOF
chmod +x /tmp/askpass.sh
export SSH_ASKPASS=/tmp/askpass.sh SSH_ASKPASS_REQUIRE=force DISPLAY=:0
ssh -n -o StrictHostKeyChecking=accept-new unitree@192.168.123.164 'uname -m'
```

> 若 Python 的 `pty.fork()` 报 `out of pty devices`，就用上面的 `SSH_ASKPASS` 方式，不依赖 pty。

### 第 1 步：两边都查架构（最关键）

```bash
uname -m                                   # 本机：x86_64
file "$S/deploy/robots/g1_29dof/build/g1_ctrl"   # 本机二进制：x86-64
ssh -n unitree@192.168.123.164 'uname -m'  # 机器人：aarch64
```

**架构不一致 = 二进制必须重编**，否则直接报 `Exec format error`。

### 第 2 步：建目录，再 scp

新版 scp 用 SFTP，目标目录不存在会失败，所以先 `mkdir`：

```bash
ssh -n unitree@192.168.123.164 'mkdir -p /home/unitree/sim2sim_deploy'
scp -r "$S/deploy" unitree@192.168.123.164:/home/unitree/sim2sim_deploy/
```

- **一定放进独立目录**（如 `~/sim2sim_deploy/`），不要覆盖机器人自带 `~/deploy`，那里面是官方程序和其他服务依赖的库。
- 传完核对：`du -sh`、`ls` 检查 `config.yaml` 和 `policy.onnx` 是否在。

### 第 3 步：在机器人上准备 ARM 依赖

机器人通常已装好 `aarch64` 版 onnxruntime 与 DDS 库，只需确认并复制到新目录：

```bash
ssh -n unitree@192.168.123.164 '
D=/home/unitree/sim2sim_deploy/deploy
cp -a /home/unitree/deploy/thirdparty/onnxruntime-linux-aarch64-1.22.0 $D/thirdparty/
rm -rf $D/robots/g1_29dof/build     # 删掉传过去的 x86 编译产物
'
```

依赖检查：`ldconfig -p | grep -i "ddsc\|onnxruntime\|fmt"`；SDK 头/库一般在 `/opt/unitree_robotics`。

### 第 4 步：CMakeLists 改成架构自适应

PC 版的 `CMakeLists.txt` 常把 onnxruntime 路径写死为 `onnxruntime-linux-x64-1.22.0`，要改成按架构选择。核心改动：

```cmake
set(CMAKE_PREFIX_PATH ${CMAKE_PREFIX_PATH} "/opt/unitree_robotics")
link_directories(/opt/unitree_robotics/lib)
find_package(Boost REQUIRED COMPONENTS program_options)
find_package(yaml-cpp REQUIRED)

if(CMAKE_SYSTEM_PROCESSOR STREQUAL "aarch64")
  set(ONNXRUNTIME_DIR "${PROJECT_SOURCE_DIR}/../../thirdparty/onnxruntime-linux-aarch64-1.22.0")
else()
  set(ONNXRUNTIME_DIR "${PROJECT_SOURCE_DIR}/../../thirdparty/onnxruntime-linux-x64-1.22.0")
endif()

include_directories(/usr/include/eigen3 /usr/local/include/ddscxx
  /usr/local/include/iceoryx/v2.0.2 /opt/unitree_robotics /opt/unitree_robotics/include
  include ${ONNXRUNTIME_DIR}/include ${PROJECT_SOURCE_DIR}/../../include/)
link_libraries(unitree_sdk2 ddsc ddscxx rt pthread
  Boost::program_options yaml-cpp fmt
  ${ONNXRUNTIME_DIR}/lib/libonnxruntime.so.1.22.0)
# 其余 add_library / add_executable 保持原样
```

传过去：`scp <改好的CMakeLists.txt> unitree@192.168.123.164:$D/robots/g1_29dof/CMakeLists.txt`

### 第 5 步：就地编译并验证

```bash
ssh -n unitree@192.168.123.164 '
D=/home/unitree/sim2sim_deploy/deploy
cd $D/robots/g1_29dof && mkdir -p build && cd build
cmake .. && make -j4
B=./g1_ctrl
file $B | cut -c1-120          # 应为 ARM aarch64
readelf -d $B | grep -i runpath
ldd $B | grep -i "not found" || echo "依赖齐全"
$B --help                      # 能打印参数即正常
'
```

### 第 6 步：按正确网卡启动

```bash
ssh unitree@192.168.123.164
cd /home/unitree/sim2sim_deploy/deploy/robots/g1_29dof/build
./g1_ctrl -n lo     # 板载程序与本体固件走 lo；不通再试 -n eth0
```

看到 `Connected to robot.` → `FSM: Start Passive` 即正常；之后按手柄 `L2+上` → `R1+X`。

---

## 三、常见报错速查表

| 现象 | 原因 | 解决 |
|---|---|---|
| `out of pty devices` | 容器无可用 pty，无法用 pty 驱动 ssh 输密码 | 用 `SSH_ASKPASS` 方式（第 0 步） |
| `scp: realpath ... No such file` / `path canonicalization failed` | 新版 scp 要求目标目录已存在 | 先 `mkdir -p` 目标目录再 scp |
| `cannot execute binary file: Exec format error` | 传的是 x86 二进制，机器人是 ARM | 按第 3~5 步在机器人上重编 |
| `ldd` 有 `not found`；或 RUNPATH 指向 x64 onnxruntime | 库架构不对 / 路径写死 | 复制 aarch64 onnxruntime，改 CMakeLists 架构自适应 |
| `The other process is using the lowcmd channel` | 已有别的程序占用 `rt/lowcmd` | 先关掉其它控制器/运控进程 |
| 一直停在 `Waiting for connection to robot...` | 网卡不对，收不到 lowstate | 板载优先 `-n lo`，不通换 `-n eth0` |
| `Unmatched robot type.` | `mode_machine` 与机型不符 | 确认 29DOF 对应 `mode_machine=5` |

---

## 四、本次真机部署实战排错记录（真实发生）

以下按实际发生的顺序记录，每一条都是「真实报错 → 原因 → 当时怎么解决」。下次遇到相同报错可直接对照。

### 实战 1：ping 不可用，无法用常规方式测连通

```text
ping: socktype: SOCK_RAW
ping: socket: 不允许的操作
ping: => missing cap_net_raw+p capability or setuid?
```

- **原因**：容器没有 `cap_net_raw` 权限，ping 需要原始套接字。
- **解决**：不依赖 ping，直接用 Python 连 SSH 端口测可达性，顺便能拿到服务端 banner：

```python
import socket
s = socket.socket(); s.settimeout(3)
s.connect(('192.168.123.164', 22))
print(s.recv(100))   # 输出 SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.11 → 通
```

### 实战 2：本机没有 sshpass / pexpect / paramiko，且 pty 用不了

```text
$ which sshpass          → 无
$ import pexpect         → ModuleNotFoundError
$ import paramiko        → ModuleNotFoundError
$ python3 pty.fork()     → OSError: out of pty devices
```

- **原因**：环境精简，既没装免交互密码工具，也没有可用 pty 设备，所以最初用 `pty.fork()` 驱动 ssh 输密码的路子直接失败。
- **解决**：改用 `SSH_ASKPASS` 环境变量方案（见第 0 步），`ssh -n` + `SSH_ASKPASS_REQUIRE=force` 让 ssh 从脚本读密码，完全不依赖 pty 和第三方包。**这是本环境登录机器人的最终可用方式，后续所有 ssh/scp 都靠它。**

### 实战 3：scp 报目标路径不存在

```text
scp: realpath /home/unitree/sim2sim_deploy/: No such file
scp: upload "/.../deploy": path canonicalization failed
scp: failed to upload directory ... to /home/unitree/sim2sim_deploy/
```

- **原因**：较新的 OpenSSH scp 默认走 SFTP，要求目标目录**必须已经存在**，不能像老版那样自动创建末级目录。
- **解决**：先 `ssh ... 'mkdir -p /home/unitree/sim2sim_deploy'`，再执行 `scp -r`，一次成功（103M 的 deploy 完整传入）。

### 实战 4：架构不匹配，x86 二进制在机器人上直接报格式错误

```text
# 本机
uname -m                          → x86_64
file .../g1_29dof/build/g1_ctrl   → ELF 64-bit LSB pie executable, x86-64
# 机器人
uname -m                          → aarch64   (Linux 5.10.104-tegra，Ubuntu 20.04)
# 直接运行传过去的二进制
.../g1_ctrl --help
→ bash: .../g1_ctrl: cannot execute binary file: Exec format error
```

- **原因**：PC 是 x86-64，机器人是 ARM64（Jetson），二进制指令集完全不同，CPU 直接拒绝执行。
- **解决**：不传可执行文件，改为在机器人上**就地重编 ARM 版**（第 3~5 步）。这是整个部署最核心的一步。

### 实战 5：CMakeLists 写死 x64 onnxruntime + 机器人已有官方 deploy 不能动

- **现场情况**：
  - 本地 `g1_29dof/CMakeLists.txt` 里 onnxruntime 路径写死 `onnxruntime-linux-x64-1.22.0`；
  - 机器人自带 `~/deploy` 是**官方版**（`~/deploy/robots/g1`，`policy_dir: config/policy/velocity`），里面有 aarch64 的 `onnxruntime-linux-aarch64-1.22.0` 和其他服务依赖的库；
  - 机器人上 `~/deploy/robots/g1_29dof` 目录**并不存在**，且已装好 `cmake / g++ / make`、`libddsc.so.0 / libddscxx.so.0`、`libboost_program_options / libyaml-cpp / libfmt / eigen`，SDK 头在 `/opt/unitree_robotics`。
- **解决**：
  1. **不覆盖**机器人自带 `~/deploy`，把我们的 deploy 放到独立目录 `/home/unitree/sim2sim_deploy/deploy`；
  2. 把机器人自带的 `onnxruntime-linux-aarch64-1.22.0` 复制到新目录的 `thirdparty/`；
  3. 把 CMakeLists 改成架构自适应（第 4 步），加上 `/opt/unitree_robotics` 头/库路径；
  4. 删掉传过去的 x86 `build/`，`cmake .. && make -j4` 编译成功。
- **验证**：
  ```text
  file g1_ctrl        → ELF 64-bit LSB shared object, ARM aarch64
  readelf -d g1_ctrl  → RUNPATH: [/opt/unitree_robotics/lib:.../onnxruntime-linux-aarch64-1.22.0/lib]
  ldd g1_ctrl         → 无 "not found"
  ./g1_ctrl --help    → 正常打印 -h/-v/--log/-n[--network]
  ```

### 实战 6：启动不是裸跑，且 `--help` 末尾有个无害异常

- **现象**：`./g1_ctrl --help` 打印完参数后，末尾出现 `terminate called without an active exception`。
- **原因**：`g1_ctrl` 启动时构造了一个后台读键盘的线程，`exit(0)` 退出时该线程未 join，触发 C++ 终止异常；**仅发生在退出瞬间，不影响正常运行**。
- **启动时真正要注意的**：必须带网卡参数 `-n`（`--network`），不能直接 `./g1_ctrl`。查机器人现有的 `~/g1_deploy_min/run_sim.sh` 用的是 `-n lo`，确认板载程序与本体固件走本地回环，所以最终启动命令为：

```bash
cd /home/unitree/sim2sim_deploy/deploy/robots/g1_29dof/build
./g1_ctrl -n lo     # 若一直 Waiting for connection，再试 -n eth0
```

- **另一个环境差异**：机器人上没有 Python 的 `cyclonedds` / `unitree_sdk2py`，所以之前 PC 上那个 `watch_lowstate.py` 不能直接搬到机器人跑；要在真机核对关节/IMU，需用 C++ 版读状态工具或先在机器人装 Python DDS 环境。

### 实战小结（本次踩坑顺序）

```text
ping 失败 → 用 socket 测端口
无 sshpass/pty → 用 SSH_ASKPASS
scp 目标目录不存在 → 先 mkdir
x86 二进制 Exec format error → 机器人就地重编 ARM
CMakeLists 写死 x64 + 自带 deploy 不能覆盖 → 独立目录 + 架构自适应 + 复用 aarch64 onnxruntime
启动不能裸跑 → ./g1_ctrl -n lo
```

---

## 五、安全与好习惯

- **独立目录部署**，绝不覆盖机器人自带 `~/deploy`。
- **先只读探测**：`--help`、`ldd`、`file`、`uname -m` 都不驱动电机，可放心做。
- **真机启动前**：吊架承重、急停员就位、从 Passive 起步；不要一上来就给速度指令。
- **换策略/换配置**：只改 `config.yaml` 的 `policy_dir` 或替换 `policy.onnx`，重启 `g1_ctrl` 即可，不用重编。
- **重新编译**：只改了 C++ 源码时才需要 `cd build && make`。
