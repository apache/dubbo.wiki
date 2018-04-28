Q: Where is dubbo-admin?
>A: dubbo-admin has been moved from core repository to https://github.com/apache/incubator-dubbo-ops since 2.6.1

Q: What's the difference between version 2.6.x and version 2.5.x ?

>A:
>* Currently, dubbo keeps two versions evolve in parallel: 2.5.x, 2.6.x, check #1208 for detailed version management plan.
>* For contributors, please make sure all changes on the right base branch, that is, only use 2.5.x branch for bugfixes, otherwise use master.
>* For committers, make sure select the right label and target branch for every PR, make sure 2.5.x merge to master as soon as possible.
>* Feature Version：higher version, e.g. 2.6.x. We add new features to this version, so applications have opportunities try new features. And also we will merge changes made in the GA version.
>* BugFix Version：lower version，e.g. 2.5.x. This is called the GA version, which can be applied in production. We are supposed only to fix bugs in this version, and increase the third version number when release.


Q: dubbo-admin在tomcat下部署报： Could not open ServletContext resource [/WEB-INF/applicationContext.xml]  
参考提问 [issue#735](https://github.com/alibaba/dubbo/issues/735)  
>A: 请使用3.x及以下版本的spring运行dubbo-admin。最新版本的开源webx无法兼容spring4.x及以上

Q: 工程在docker bridag网络环境部署时，如何设置注册宿主机ip地址  
参考提问 [issue#742](https://github.com/alibaba/dubbo/issues/742)  
>A: dubbo支持在启动阶段通过命令行参数指定注册的ip、port；具体使用方法可参照[dubbo-docker-sample](https://github.com/dubbo/dubbo-docker-sample)
