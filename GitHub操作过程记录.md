---
AIGC:
  Label: 1
  ContentProducer: 001191320114777023172010000
  ProduceID: voiceassistant-e081851dbc71c8d1
  ReservedCode1: {"SecurityData":{"Type":"TC260PG","Version":1,"Bindings":[{"Type":"Hash","AlgID":"2.16.840.1.101.3.4.2.1","Value":"e081851dbc71c8d175c2fcbe85b4542dea28860ed99ce960ed059c880c950b20"}],"PrivSD":[],"PubSD":[{"AlgID":"1.2.840.113549.1.1.10","Type":"DS","TBSData":[{"Type":"Bnd"},{"Type":"Md"}],"Signature":"09723ffbe21270477bf2a5f3c834bae73c8531b2459044d4d316f38dc1dc5f7a0afecda21949275992e561eed29e9af7808a771024c619c8bfac348f0c8d1fc1772ff40c3612cdb534c5ed925ba72b13f4b8397655a0302a3ef0e4b93140bed1d4181640375ccea81fa2658d07c4975216f0c492b2b79d385b8b5d149252272e66f12d4af037392575a4a735e9babf2488d60775ef42d9008c867939cb5ba01efa601e837bbb439393a492cd880b487e3843b8df81f7e8ebcfd2ee1b9f0eeaae4f918fc792a7d43a0ae6da3a43aa65949bc5a4e70ae8a3e9cf5e28f93a768a40fc2563393a0b4110836674c439170e6ef000b20e8ffaedf7889cc8fbf572c0df593d53cc70c63340f8189125a21eb5d66113f8f83c8ad6846d47eca22c64ef4948ab08ac5e93cc6a08338030b3a17ac5c2befb7c5d4678b145c1b2242974af0c620d866daf7877a92a9a13a3ff6d71616842859550452546369cccc34e6449e63a426d8fddcbae43044f50dca5b1747b516a1a31ed308f44352d43c3fc30b561"}]}}
  ContentPropagator: 001191320114777023172010000
  PropagateID: voiceassistant-e081851dbc71c8d1
---
# GitHub 入门实操记录

> 日期：2026-12-20（周日）
> 账号：zys93
> 环境：Windows 笔记本 + 手机热点

---

## 一、今天做了什么

1. 注册 GitHub 账号（zys93）
2. 创建第一个仓库，勾选 Add a README file
3. 尝试用命令行 git clone 拉取仓库，失败
4. 排查网络问题：公司网络 DNS 被劫持，换手机热点仍不通
5. 改用网页上传方式，完成文件提交

---

## 二、创建仓库的步骤

1. 打开 github.com，登录账号
2. 点右上角 **+** 号 → **New repository**
3. 填写仓库名：只能用英文、数字、点、横线、下划线，不能有中文和空格
4. 选 **Public**（公开）或 **Private**（私有），新手建议 Public
5. 勾选 **Add a README file**
6. 点 **Create repository**

### 注意事项

- 仓库名不要用中文
- 勾了 README 就不能再在创建时选 .gitignore 和 license 模板（会冲突）
- 创建成功后自动跳到仓库首页

---

## 三、网页上传文件的步骤

1. 打开仓库页，确认右上角是自己的账号
2. 点绿色按钮 **Add file** → **Upload files**
3. 把文件拖进虚线框，或点 **choose your files** 选择
4. 往下滚，填提交说明（比如「添加第一个文件」）
5. 点 **Commit changes**
6. 等几秒，页面跳回仓库首页，文件出现在列表里

### 注意事项

- 文件名建议用英文，避免后续命令行出问题
- 公开仓库谁都能看，不要传公司文件、图纸、密钥、身份证号
- 网页上传不经过 Git 命令行，练的是「远程仓库」这一环

---

## 四、遇到的网络问题与排查过程

### 现象

```
ping github.com  →  20.6.7.17（不是 GitHub 真实 IP）
git clone        →  Connection was reset
```

### 排查步骤

1. **改 DNS**：手动设成 8.8.8.8 / 114.114.114.114，无效
2. **换手机热点**：电脑连上热点，拿到 192.168.43.4，仍然不通
3. **判断**：公司网络在出口层做了 DNS 劫持或透明代理；移动运营商访问 GitHub 也不稳定

### 结论

- 不是本地设置的问题，改 DNS、换网络都解决不了
- 国内访问 GitHub 受网络环境影响，属于常见现象

---

## 五、三种解决方案

### 方案一：网页上传（推荐新手）

- 优点：不需要命令行，浏览器能打开就能传
- 缺点：只能上传文件，不能体验 add / commit / push

### 方案二：配代理

```bash
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```

- 端口按代理软件实际端口改，Clash 默认 7890
- 取消代理：

```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```

### 方案三：镜像加速

```bash
git clone https://ghfast.top/https://github.com/zys93/仓库名.git
```

- 镜像站有时效性，不一定长期可用

---

## 六、Git 核心概念

### 四个区域

| 区域 | 说明 |
| :--- | :--- |
| 工作区 | 电脑上能看到的文件夹 |
| 暂存区 | 用 git add 把改动放进来 |
| 本地仓库 | 用 git commit 生成版本快照 |
| 远程仓库 | 用 git push 推到 GitHub |

### 三条核心命令

```bash
git add .              # 把改动放进暂存区
git commit -m "说明"   # 生成一个版本快照
git push               # 推到远程仓库
```

### 首次使用要配置身份

```bash
git config --global user.name "zys93"
git config --global user.email "你的邮箱"
```

---

## 七、常用命令速查

```bash
git status                  # 看当前状态
git log                     # 看提交历史
git diff                    # 看改了什么
git clone 仓库地址           # 把远程仓库拉到本地
git pull                    # 拉取远程最新代码
git remote -v               # 看远程仓库地址
```

---

## 八、下一步计划

- [ ] 回家用宽带再试一次 git clone
- [ ] 学会 add / commit / push 完整流程
- [ ] 配置 SSH 密钥，免密码推送
- [ ] 建一个 .gitignore 文件，排除不需要提交的内容

---

## 九、经验总结

1. **网络问题不要死磕**：国内访问 GitHub 不稳定是常态，换网络、改 DNS 往往无效，及时换方案
2. **网页上传是保底方案**：命令行走不通时，网页上传一样能完成提交
3. **先跑通流程，再深究原理**：新手最容易卡在环境配置上，先把「建仓库 → 传文件」走通，有成就感再深入
4. **公开仓库要注意隐私**：传之前想一下，这个文件能不能给全世界看


**内容由AI生成**

