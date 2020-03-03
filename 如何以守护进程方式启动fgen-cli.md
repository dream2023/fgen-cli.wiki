> 如果需要将fgen-cli部署到服务器，就需要以守护进程的方式启动，这里推荐 [pm2](https://www.npmjs.com/package/pm2) 进行管理

## 基本使用

```bash
pm2 start fgen # 默认端口 54321
```

## 指定端口
```bash
pm2 start fgen --node-args="p=9090"
```

然后打开浏览器，输入IP加端口就可以愉快的访问了(*^▽^*)