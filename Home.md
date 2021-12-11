## hugo

### Step1. 安装 hugo

```yarn
choco install hugo -confirm

choco install hugo-extended -confirm
```

### Step2. 构建 hugo 项目

```yarn
hugo new site my-project
```

### Step3. 添加 theme 主题

```yarn
git init

git clone https://github.com/zzossig/hugo-theme-zdoc.git themes/zdoc
```

### Step4. 将 `themes/zdoc/exampleSite` 中的所有文件复制到项目根目录中,(并且将content blog中的两个rich-content.md删除，因为有bug),然后在根目录中启动开发服务

```yarn
hugo server
```

### Step5. 生产构建

> 将两个 config.toml 中的 baseURL 配置为实际的 URL 

```base
baseURL = 'https://xxx.github.io/'
```

```yarn
hugo -D
```

### Step6. 将生成的public中的所有文件push到github的‘用户名.github.io’项目中

### Step7. 最后访问 `https://xxxx.github.io` 即可看到页面
