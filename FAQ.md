Q: Where is dubbo-admin?
>A: dubbo-admin has been moved from core repository to https://github.com/apache/incubator-dubbo-ops since 2.6.1


Q: dubbo-admin在tomcat下部署报： Could not open ServletContext resource [/WEB-INF/applicationContext.xml]  
参考提问 [issue#735](https://github.com/alibaba/dubbo/issues/735)  
>A: 请使用3.x及以下版本的spring运行dubbo-admin。最新版本的开源webx无法兼容spring4.x及以上

Q: 工程在docker bridag网络环境部署时，如何设置注册宿主机ip地址  
参考提问 [issue#742](https://github.com/alibaba/dubbo/issues/742)  
>A: dubbo支持在启动阶段通过命令行参数指定注册的ip、port；具体使用方法可参照[dubbo-docker-sample](https://github.com/dubbo/dubbo-docker-sample)