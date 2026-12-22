# help-overdispersion

- 功能说明：features/assistant/claw-count-regression.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-overdispersion/。用本机构建的 Scholay 前端 0bd9ae7ca 渲染，不连线上；示例账号“林屿”是虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R 的 MASS 包 quine，146 名学生一学年的缺课天数，按 Sex 分组。
- 结果：女生 80 人，平均 15.225，方差 253.80；男生 66 人，平均 17.955，方差 276.69；离散比 2318.6 ÷ 144 = 16.10；θ = 1.074；率比 1.179，95% CI（±1.96 标准误）泊松 1.089–1.277、准泊松 0.856–1.625、负二项 0.852–1.631；P = 5.3e-05、0.316、0.319；AIC 2649.7 与 1123.3。
- 未应答的接口只有站点配置类读取。

计算与画图脚本（R 4.6.2）：

```r
library(MASS); cat(R.version.string,"\n")
d <- quine; write.csv(d,"quine.csv",row.names=FALSE)
print(aggregate(Days~Sex,d,function(x)c(n=length(x),sum=sum(x),mean=mean(x),var=var(x),ratio=var(x)/mean(x))))
p <- glm(Days~Sex,poisson,d); q <- glm(Days~Sex,quasipoisson,d); n <- glm.nb(Days~Sex,d)
phi <- sum(resid(p,"pearson")^2)/p$df.residual; cat("phi",phi,"sqrt",sqrt(phi),"theta",n$theta,"SE",n$SE.theta,"\n")
tab <- t(sapply(list(poisson=p,quasi=q,nb=n),function(m){s<-coef(summary(m))[2,];c(RR=exp(s[[1]]),lo=exp(s[[1]]-1.96*s[[2]]),hi=exp(s[[1]]+1.96*s[[2]]),se=s[[2]],p=s[[4]])})); print(tab)
cat("AIC",AIC(p),AIC(n),"NB pearson",sum(resid(n,"pearson")^2)/144,"\n")
f <- glm(Days~Sex+Eth+Age+Lrn,poisson,d); cat("full phi",sum(resid(f,"pearson")^2)/f$df.residual,"df",f$df.residual,"\n")
fn <- glm.nb(Days~Sex+Eth+Age+Lrn,d); print(coef(summary(fn))[2,]); cat("theta",fn$theta,"\n")
mu <- fitted(p); th <- n$theta; b <- c(-1,0,4,9,14,19,24,29,39,Inf); lab <- c("0","1–4","5–9","10–14","15–19","20–24","25–29","30–39","40 及以上")
obs <- table(cut(d$Days,b)); ep <- sapply(1:9,function(i)sum(ppois(b[i+1],mu)-ppois(b[i],mu))); en <- sapply(1:9,function(i)sum(pnbinom(b[i+1],size=th,mu=mu)-pnbinom(b[i],size=th,mu=mu)))
print(data.frame(lab,obs=as.vector(obs),pois=round(ep,2),nb=round(en,2)))
cat(">=30",sum(d$Days>=30),sum(ep[8:9]),sum(en[8:9]),"\n")
fam <- "PingFang SC"
png("fig1.png",1500,1000,res=170,type="quartz"); par(mar=c(4.5,4.8,1,1),family=fam)
h <- barplot(as.vector(obs),names.arg=lab,col="#c9d6e6",border=NA,ylim=c(0,72),las=1,cex.names=.85,xlab="一学年缺课天数",ylab="学生人数")
lines(h,ep,type="b",pch=17,lwd=2,lty=2,col="#c0504d"); lines(h,en,type="b",pch=19,lwd=2.5,col="#2e7d4f")
legend("topright",c("实际人数（共 146 人）","泊松模型预计","负二项模型预计"),pch=c(15,17,19),lty=c(NA,2,1),lwd=2,pt.cex=c(2,1,1),col=c("#c9d6e6","#c0504d","#2e7d4f"),bty="n"); dev.off()
png("fig2.png",1500,800,res=170,type="quartz"); par(mar=c(4.5,7.5,1,9),family=fam)
cl <- c("#c0504d","#3b6ea5","#2e7d4f"); y <- 3:1
plot(tab[,1],y,xlim=c(.8,1.7),ylim=c(.5,3.5),log="x",pch=19,cex=1.4,col=cl,yaxt="n",xaxt="n",ylab="",xlab="缺课率之比（男生比女生，对数刻度）")
axis(1,c(.8,1,1.2,1.4,1.6)); abline(v=1,lty=2,col="grey50"); segments(tab[,2],y,tab[,3],y,lwd=3,col=cl)
axis(2,y,c("泊松回归","准泊松回归","负二项回归"),las=1,tick=FALSE); axis(4,y,sprintf("%.2f（%.2f～%.2f）",tab[,1],tab[,2],tab[,3]),las=1,tick=FALSE); dev.off()
```
