# ros2 humble

使用鱼香ros一键安装

官网： https://fishros.github.io/install/#/
github: https://github.com/fishros/install

```shell
# 一键安装
wget http://fishros.com/install -O /tmp/fishros && bash /tmp/fishros

# 依次输入：
1 # 一键安装(推荐):ROS
2 # 高手模式
2 # 不更换继续安装
1 # 中科大镜像源
1 # humble(ROS2)
1 # humble(ROS2)桌面版

# 在 ~/.zshrc 文件末尾添加一下命令
source /opt/ros/humble/setup.zsh
```


# CloudCompare（Flatpak 安装）

安装 Flatpak 并添加 Flathub 源：
```shell
sudo apt update
sudo apt install -y flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo

# 验证：运行以下命令，能看到列表中包含 `flathub` 即表示配置成功。
flatpak remotes
```

安装 CloudCompare：
```shell
flatpak install flathub org.cloudcompare.CloudCompare

# 依次输入：
y
y

# 成功会输出
Installation complete.
```

运行CloudCompare
```shell
flatpak run org.cloudcompare.CloudCompare
```