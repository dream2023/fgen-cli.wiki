> 如果需要将fgen-cli部署到服务器，就需要以守护进程的方式启动，这里推荐 [forever](https://www.npmjs.com/package/forever) 进行管理

## 安装 forever
``` bash
npm install forever -g
```

## 基本使用

```bash
which fgen
# /root/node/bin/fgen # 这里是输出fgen的路径

forever start fgen /root/node/bin/fgen
```

## 指定端口
```bash
forever start fgen /root/node/bin/fgen -p 9090
```

然后打开浏览器，输入IP + 端口就可以愉快的访问了(*^▽^*)

> 可以通过 `forever list` 查看进程情况， 并通过 `logfile` 查看输出结果