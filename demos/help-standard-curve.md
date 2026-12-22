# help-standard-curve

- 功能说明：features/assistant/claw-standard-curve.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-standard-curve/。用本机构建的 Scholay 前端 0bd9ae7ca 渲染，不连线上；示例账号“林屿”是虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R 自带的 DNase 数据，Run 1，8 个浓度各 2 孔。三份样品的光密度（0.25、0.80、1.90）和 10 倍稀释是示例值。
- 结果：A = −0.0079，B = 2.3772，xmid = 1.5074（4.51 ng/mL），scal = 1.0626（斜率 0.94）；样品 0.480、2.218 ng/mL，1.90 外推得 19.7；回收率 74.9%、111.9%、100.9%、99.8%、94.9%、105.6%、97.0%、100.9%；直线拟合 R² = 0.875，反算 −0.07 与 4.02。
- 未应答的接口只有站点配置类读取。

计算与画图脚本（R 4.6.2）：

```r
cat(R.version.string,"\n")
d <- subset(as.data.frame(DNase), Run==1, c(conc,density)); print(d,row.names=FALSE)
write.csv(d,"dnase_run1.csv",row.names=FALSE)
f <- nls(density ~ Asym/(1+exp((xmid-log(conc))/scal)), d, start=list(Asym=2.3,xmid=1.5,scal=1)); print(summary(f))
g <- nls(density ~ SSfpl(log(conc),A,B,xmid,scal), d); print(summary(g)); print(anova(f,g))
p <- coef(g); inv <- function(y,p) exp(p["xmid"]-p["scal"]*log((p["B"]-p["A"])/(y-p["A"])-1))
m <- aggregate(density~conc,d,mean); m$back <- inv(m$density,p); m$rec <- 100*m$back/m$conc; print(m)
cat("ec50",exp(p["xmid"]),"slope",1/p["scal"],"R2",1-sum(resid(g)^2)/sum((d$density-mean(d$density))^2),"\n")
l <- lm(density~conc,d); print(coef(l)); cat("lin R2",summary(l)$r.squared,"\n"); print(data.frame(conc=m$conc,linback=(m$density-coef(l)[1])/coef(l)[2]))
l2<-lm(density~conc,subset(d,conc<=3.125));print(coef(l2));print(summary(l2)$r.squared)
for(y in c(.25,.8,1.9)) cat(y,inv(y,p),(y-coef(l)[1])/coef(l)[2],"\n")
V<-vcov(g); for(y in c(.25,.8)){h<-1e-5;gr<-sapply(names(p),function(k){q<-p;q[k]<-q[k]+h;(log(inv(y,q))-log(inv(y,p)))/h});cat(y,"curve se log",sqrt(t(gr)%*%V%*%gr),"\n")}

d <- read.csv("dnase_run1.csv"); g <- nls(density ~ SSfpl(log(conc),A,B,xmid,scal), d); p <- coef(g)
inv <- function(y) unname(exp(p["xmid"]-p["scal"]*log((p["B"]-p["A"])/(y-p["A"])-1)))
f <- function(x) p["A"]+(p["B"]-p["A"])/(1+exp((p["xmid"]-log(x))/p["scal"]))
xs <- exp(seq(log(.03),log(30),length=300)); at <- c(.05,.2,.4,.8,1.6,3.1,6.3,12.5)
base <- function(){plot(d$conc,d$density,log="x",xlim=c(.04,28),ylim=c(0,2.1),pch=19,col="#3b6ea5",las=1,xaxt="n",xlab="DNase 浓度（ng/mL，对数刻度）",ylab="光密度（OD）");axis(1,at,c("0.05","0.2","0.4","0.8","1.6","3.1","6.3","12.5"));i<-xs<=12.5&xs>=.0488;lines(xs[i],f(xs[i]),col="#3b6ea5",lwd=2.5)}
png("fig1.png",1500,1000,res=170,type="quartz"); par(mar=c(4.5,4.8,1,1),family="PingFang SC"); base(); legend("topleft",c("标准品（每个浓度 2 孔）","四参数 logistic 曲线"),pch=c(19,NA),lty=c(NA,1),lwd=2.5,col="#3b6ea5",bty="n"); dev.off()
png("fig2.png",1500,1000,res=170,type="quartz"); par(mar=c(4.5,4.8,1,1),family="PingFang SC"); base()
rect(12.5,-1,100,3,col="#00000010",border=NA); lines(xs[xs>=12.5],f(xs[xs>=12.5]),lty=3,col="#3b6ea5",lwd=2)
y<-c(.25,.8,1.9); x<-inv(y); cl<-c("#2e7d4f","#2e7d4f","#c0504d"); segments(.03,y,x,y,lty=2,col=cl); segments(x,c(-1,-1,.3),x,y,lty=2,col=cl); points(x,y,pch=18,cex=1.6,col=cl)
text(.042,y+.06,paste0(c("S1","S2","S3"),"  OD ",c("0.25","0.80","1.90")),adj=0,col=cl); text(x[1:2]*1.08,.03,c("0.48","2.22"),adj=0,col=cl[1:2]); text(18.2,.12,"超出最高\n标准品",col="#c0504d",cex=.8); dev.off()
```
