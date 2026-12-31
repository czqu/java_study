#### Windows 安装

---

> [Python 官网](https://www.python.org/)

- 打开官网下载安装包

  ![官网界面1](../../../../_assets/cc0c2df8deb3aaf11d4aca6e.webp)

- 安装包介绍

  ```css
  Python 3.6.8 --> Python版本
  Windows X86 web-based installer -->32位 web在线安装，下载包很小
  Windows X86 executable installer -->32位 常见以 .exe 结尾可执行安装包 # 推荐这个
  Windows X86 embeddable zip file -->32位 Zip的源码压缩包
  # 请根据系统 64/32 选择 下载
  X86 --> 32位系统
  X86-64 --> 64位系统
  ```

![安装包介绍](../../../../_assets/d74b9d7f99c28d6514df7b7c.webp)

- 安装

  > # 勾选 Add Python 3.6 to PATH ---> 自动配置环境变量

  - Install Now `默认设置`

  ![安装界面](../../../../_assets/7df32a047d9d1f653178acca.webp)

  - Customize installation `自定义安装选项`

  ![Customize_installation](../../../../_assets/c2670e97e15ed2fd96adb8a2.webp)

  > 勾选 pip
  >
  > 其他可根据情况勾选

  ![Advanced](../../../../_assets/d0ee00fb3496eb87cf3454b1.webp)

  > 根据自身情况可选择勾选与修改，一般默认即可
  >
  > 继续 Install 即可

  ![安装完成](../../../../_assets/23defd167e02b6e561da62e2.webp)

##### 验证安装

- 组合键(Win + R) 打开运行，输入`cmd`

  ![win键](../../../../_assets/ec9bd1ab4f54154102c367c8.webp)

  ![cmd](../../../../_assets/d110df276f22b35cdcf8c787.webp)

  ```python
  #命令行界面输入
  pip -V
  python # 进入后 exit()可退出
  # 输出如图示
  ```

  ![cmd验证](../../../../_assets/922b59563f0e8fe7730575b1.png)

- 安装结束

#### Liunx 安装

---

##### 前言

> Liunx 发行版自带 Python2 版本
>
> 命令行 python2 | python 即可进入交互式界面

##### 下载安装包

- 安装依赖包

  ```python
  sudo yum install -y openssl-devel bzip2-devel expat-devel gdbm-devel readline-devel sqlite-devel
  ```

- 下载安装包

  ```python
  wget https://www.python.org/ftp/python/3.6.5/Python-3.6.5.tgz
  # 其他版本可在官网下载，以3.65为例
  ```

  > [Python 官网](https://www.python.org/ftp/python)

  ![liunx_下载](../../../../_assets/ab5d983effbf80ccf646e087.png)

##### 安装

- 解压安装

  ```python
  tar -zxvf Python-3.6.5.tgz # 解压安装包
  ```

- 编译安装

  ```python
  # 进入解压后文件夹
  cd Python-3.6.5
  # 创建安装目录
  mkdir /usr/local/python3
  # 指明安装路径
  ./configure -prefix=/usr/local/python3
  # 编译安装
  sudo make && make install
  ```

  ![liunx安装成功](../../../../_assets/b4ab634e7f481c9943bcaf11.png)

- 建立软连接

  ```python
  #为python3创建软连接
  sudo ln -s /usr/local/python3/bin/python3 /usr/bin/python3
  #为pip3创建软连接
  sudo ln -s /usr/local/python3/bin/pip3 /usr/bin/pip3
  ```

##### 验证

```python
# shell界面 输入
python3
# shell输入
pip3 -V  # V大写
```

![linux_python_验证.png](../../../../_assets/91b247b33207f81dbda1d780.png)

![liunx_pip 验证](../../../../_assets/4514b7a72346ac5f84f21972.png)

##### Python2

- 前面提到 Liunx 自带 Python2 版本，但是没有 pip 包管理工具

- 安装 Python2 pip 包管理工具

  ```python
  # 安装依赖
  sudo yum -y install epel-release
  # 安装pip
  sudo yum install python-pip
  # 验证
  pip -V
  ```

  ![python2_pip验证](../../../../_assets/503c184860cf121b4e9f8fca.png)

---

#### Mac 下安装 Python

> [Python 官网](https://www.python.org)

##### 源码安装

> Mac 也是类 unix 系统,也可参考 Liunx 下安装 Python 方式一致

##### 安装包安装

- 下载 Mac 安装包

  ![Mac安装包](../../../../_assets/1c7c21b96b32af8b5181b248.webp)

  ***

  > 根据系统位数,下载相应版本 pkg 安装即可

  ![Mac下载1](../../../../_assets/7582ea550288a06f1d3ff12f.webp)

  - 双击安装即可

    ![Mac安装](../../../../_assets/e214750d780aa06565e68be4.webp)

##### 验证

```shell
# shell 下
pip -V #v 大写
python3
```

![mac验证](../../../../_assets/fdd05bcd2eade91cb8278975.webp)
