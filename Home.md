# Cube Rhythm 制谱教程
## 1. 前期准备
Malody

Cube Rhythm服务端

一个能用的文本编辑器
## 2.创建一个谱面文件和配置文件
谱面文件名应为 [song].sk

谱面配置文件名应为 [song]_properties.sk

### 谱面文件格式

![image](https://github.com/user-attachments/assets/7d7a04a8-ff00-4207-83fa-8aff757c2ea1)

### 谱面配置文件格式

![image](https://github.com/user-attachments/assets/965060ef-1329-431e-96c7-29a3f51a5465)

## 3.了解Note类型
### Tap
玩家需要将准星对准音符，在到达判定面时单击鼠标左或右键

Note格式：

**tap(time, face, x, y, glowing)**

time: 音符落到判定面上的时间，数值（单位为秒）

face: 音符出现在哪个判定面上，文本，可填"w","a","s","d"分别代表前、左、后、右

x: 音符出现的X坐标值（无论该音符从何处出现，都填位于"w"判定面时的X坐标），数值

y: 音符出现的Y坐标值（无论该音符从何处出现，都填位于"w"判定面时的Y坐标），数值

glowing: 该音符是否发光，填true或false

### Double
玩家需要将准星对准音符，在到达判定面时同时按下鼠标左右键

Note格式：

**tap(time, face, x1, y1, x2, y2, glowing)**

time: 音符落到判定面上的时间，数值（单位为秒）

face: 音符出现在哪个判定面上，文本，可填"w","a","s","d"分别代表前、左、后、右

x1: 音符1出现的X坐标值（无论该音符从何处出现，都填位于"w"判定面时的X坐标），数值

y1: 音符1出现的Y坐标值（无论该音符从何处出现，都填位于"w"判定面时的Y坐标），数值

x2: 音符2出现的X坐标值（无论该音符从何处出现，都填位于"w"判定面时的X坐标），数值

y2: 音符2出现的Y坐标值（无论该音符从何处出现，都填位于"w"判定面时的Y坐标），数值

**x1必须大于x2，即音符1必须在音符2左边，否则连接线渲染会出问题**

glowing: 该音符是否发光，填true或false

### Drag
玩家需要在音符到达判定面时将准星对准音符，无需按键

Note格式：

**drag(time, face, x, y, glowing)**

time: 音符落到判定面上的时间，数值（单位为秒）

face: 音符出现在哪个判定面上，文本，可填"w","a","s","d"分别代表前、左、后、右

x: 音符出现的X坐标值（无论该音符从何处出现，都填位于"w"判定面时的X坐标），数值

y: 音符出现的Y坐标值（无论该音符从何处出现，都填位于"w"判定面时的Y坐标），数值

glowing: 该音符是否发光，填true或false

### Hold
玩家需要在音符到达判定面时按住右键或连点左键，无需对准

Note格式：

**hold(time, face, x, y, glowing)**

time: 音符落到判定面上的时间，数值（单位为秒）

face: 音符出现在哪个判定面上，文本，可填"w","a","s","d"分别代表前、左、后、右

x: 音符出现的X坐标值（无论该音符从何处出现，都填位于"w"判定面时的X坐标），数值

y: 音符出现的Y坐标值（无论该音符从何处出现，都填位于"w"判定面时的Y坐标），数值

glowing: 该音符是否发光，填true或false

### Flick
玩家需要在音符到达判定面时按箭头方向旋转视角到临近的判定面

Note格式：

**flick(time, face, turn, glowing)**

time: 音符落到判定面上的时间，数值（单位为秒）

face: 音符出现在哪个判定面上，文本，可填"w","a","s","d"分别代表前、左、后、右

turn: 玩家需要旋转的方向，文本，可填"left","right"分别代表向左转和向右转

glowing: 该音符是否发光，填true或false

### Execution
该音符无实体，在音符规定的时间点执行对应的section

Note格式：

**execution(time, section)**

time: 执行section的时间点，数值（单位为秒）

section: 待执行的section，需存储到变量内，如{section1}

## 4. Malody，启动！
打开Malody导入你想打开的曲子

***

1. 点这里

![image](https://github.com/user-attachments/assets/8e520fd2-b872-443f-ab85-a158057c236c)

***

2. 再点这里

![image](https://github.com/user-attachments/assets/6e81de4c-5b22-4f8c-9d1e-d9cd6e3ff1d9)

***

3. 点自动测量

![C}ZF7{HNJM D`ATF Z3V 8F](https://github.com/user-attachments/assets/fcd31152-1b8e-48f3-908f-84a87215f80b)

***

4. 拿到偏移值

![P$I7~XZ}N74YT@U)D{T~_A9](https://github.com/user-attachments/assets/d815df29-2712-4102-8caf-18e6adb05ff2)

***

5. 找到歌曲开始时间点，将时间乘以1000

![OY$8}3~2%WL1LKPPR2EJF}G](https://github.com/user-attachments/assets/29b96b0e-f80a-4e40-8b69-17f463340986)

***

6. 将4.和5.获取的值相减，如果是个负数就没毛病

![5@THINJHHAJF}CJ Z2GL{UG](https://github.com/user-attachments/assets/093c3cdd-4279-4119-8a2d-f2feea718064)

***

7. 把6.的值填写到malody那边，把6.的值的相反数填写到Cube Rhythm的谱面配置那边

![G10VFHJQ6_{A})QGSGWZAEB](https://github.com/user-attachments/assets/8289a164-59d0-4e8c-8de2-10a09826d32f)
![`X)_6}9_NS236NN$Q)4J I8](https://github.com/user-attachments/assets/f8b78b40-0ce0-409e-a621-cd42add18c18)

***

8. 没毛病的话，Malody那边音乐会从0秒开始播放，Cube Rhythm这边可以直接照抄Malody那边的时间了

## 5. 制作资源包
找到官方的资源包，把**Malody生成的那个ogg文件**（或者你自己转码也行）放进/assets/minecraft/sounds/cr里

然后打开/assets/minecraft/sounds.json照葫芦画瓢把你的歌曲信息修改上去，这样基本就完工了

最后打开你的谱面文件，修改歌曲路径，谱面前期工作准备完毕

## 6. 开写！
打开Cube Rhythm服务端，进入服务器，输入/editor，你现在进入了一个制谱辅助工具

在你面前的7x7玻璃面板上放置音符，注意除Double外的音符只能**同时存在一个**（否则只记录第一个），Double音符**必须同时存在2个**，且**第一个音符必须在第二个音符的左边**（否则渲染连接线会出问题）

放置完成后，在聊天栏输入“朝向 时间（秒）”（例如w 11.45）这个时间你可以去Malody看，就在编辑器左边

聊天栏提示绿色的谱面代码，即为生成成功，生成的谱面代码会记录在/plugins/skript/logs/generated.log上

将进行处理，拼接到你的谱面文件上，一段谱面就制作完成了

我们强烈推荐你先放flick音符再去切换到别的判定面上写，不然你的玩家可能会对你【数据删除】
