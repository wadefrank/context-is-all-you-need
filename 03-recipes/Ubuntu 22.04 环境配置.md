# ros2 humble

使用鱼香ros一键安装

官网： https://fishros.github.io/install/#/
github: https://github.com/fishros/install

```shell
wget http://fishros.com/install -O /tmp/fishros && bash /tmp/fishros

# 依次输入
1 # 一键安装(推荐):ROS
2 # 高手模式
2 # 不更换继续安装
1 # 中科大镜像源
1 # humble(ROS2)
1 # humble(ROS2)桌面版

# 在 ~/.zshrc 文件末尾添加一下命令
source /opt/ros/humble/setup.zsh
```