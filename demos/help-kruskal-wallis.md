# help-kruskal-wallis

- 功能说明：features/assistant/claw-kruskal-wallis.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-kruskal-wallis/。用本机构建的 Scholay 前端 06de6a541 渲染，不连线上；示例账号“林屿”是虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R 包 MASS 的 Cushings，去掉 Type 为 u 的 6 行，剩 21 行。
- 结果：H 未校正 14.0121，校正后 14.0303，P = 0.000898；ε² 0.7015；方差分析 P = 0.0271，53.8 换成 20 后 0.000747；Dunn 检验 z 2.478、3.698、1.752，Holm 校正后 0.0265、0.00065、0.0798；两两 Mann-Whitney 精确检验加 Holm 校正 0.0037、0.0087、0.0193。
- 未应答的接口只有站点配置类读取。

计算脚本：

```r
library(MASS)
k<-droplevels(subset(Cushings,Type!="u")); y<-k$Tetrahydrocortisone;t<-k$Type;R<-rank(y)
print(data.frame(y,t,R)); print(tapply(y,t,function(x)c(length(x),median(x),mean(x),sd(x),quantile(x,c(.25,.75)),range(x))))
print(tapply(R,t,sum));print(tapply(R,t,mean)); n<-21; ni<-table(t)
H0<-12/(n*(n+1))*sum(tapply(R,t,sum)^2/ni)-3*(n+1); tt<-table(R);C<-1-sum(tt^3-tt)/(n^3-n);print(tt[tt>1]);cat(H0,C,H0/C,pchisq(H0/C,2,lower=F),"eps2",(H0/C)/(n-1),"eta2",(H0/C-2)/(n-3),"\n")
print(kruskal.test(y,t))
mr<-tapply(R,t,mean); s2<-n*(n+1)/12*C  
pr<-combn(levels(t),2); z<-apply(pr,2,function(q)(mr[q[2]]-mr[q[1]])/sqrt(s2*(1/ni[q[1]]+1/ni[q[2]]))); pp<-2*pnorm(-abs(z)); print(data.frame(a=pr[1,],b=pr[2,],diff=mr[pr[2,]]-mr[pr[1,]],z,p=pp,holm=p.adjust(pp,"holm")))
print(summary(aov(y~t)));print(summary(aov(log(y)~t))); y2<-y; y2[which.max(y)]<-20; print(kruskal.test(y2,t)$statistic);print(summary(aov(y2~t)))
print(suppressWarnings(pairwise.wilcox.test(y,t,p.adj="holm")))
set.seed(1);H<-kruskal.test(y,t)$statistic;cat("perm",mean(replicate(1e5,{x<-tapply(sample(R),t,sum);(12/(n*(n+1))*sum(x^2/ni)-3*(n+1))/C})>=H-1e-9),"\n"); print(shapiro.test(resid(aov(y~t)))); print(tapply(y,t,var))
```

画图脚本（两个场景共用，参数依次是 help-dose-response-ic50 和 help-kruskal-wallis 的场景目录）：

```r
o <- commandArgs(TRUE); fam <- "PingFang SC"; b <- "#3b6ea5"; r <- "#c0504d"; g <- "#d9a441"
d <- read.csv("ryegrass.csv")
f <- nls(rootl ~ lo + (up-lo)/(1+(conc/ic50)^k), d, start=list(lo=.5,up=8,ic50=3,k=3)); p <- coef(f)
z <- .3; at <- c(z,.94,1.88,3.75,7.5,15,30); lab <- c("0","0.94","1.88","3.75","7.5","15","30")
base <- function(){plot(NA,xlim=c(z*.9,34),ylim=c(0,9),log="x",axes=FALSE,xlab="阿魏酸浓度（mM，对数刻度）",ylab="根长（cm）")
 axis(1,at,lab); axis(2,seq(0,8,2),las=1); box(); x <- exp(seq(log(.6),log(33),length=400)); lines(x,predict(f,data.frame(conc=x)),col=b,lwd=2.5)
 segments(z*.9,predict(f,data.frame(conc=0)),.42,predict(f,data.frame(conc=0)),col=b,lwd=2.5); text(.5,-.33,"//",xpd=NA,cex=1.1)
 points(ifelse(d$conc==0,z,d$conc),d$rootl,pch=19,cex=1.1,col=paste0(b,"99"))}
dev <- function(n,h=860) {png(n,1500,h,res=170,type="quartz"); par(mar=c(4.5,4.8,1,1),family=fam)}
dev(file.path(o[1],"fig1.png")); base()
abline(h=p[c("up","lo")],lty=3,col="grey50"); text(30,p["up"]+.35,sprintf("上平台 %.2f cm",p["up"]),adj=1,cex=.9); text(.6,p["lo"]+.35,sprintf("下平台 %.2f cm",p["lo"]),adj=0,cex=.9)
legend("right",c("每个点是一次测量","四参数曲线"),pch=c(19,NA),lty=c(NA,1),lwd=2,col=b,bty="n",inset=c(.02,0)); dev.off()
dev(file.path(o[1],"fig2.png")); base()
mid <- (p["up"]+p["lo"])/2; ha <- p["up"]/2; xa <- p["ic50"]*((p["up"]-p["lo"])/(ha-p["lo"])-1)^(1/p["k"])
segments(z*.9,mid,p["ic50"],mid,col=r,lwd=2); arrows(p["ic50"],mid,p["ic50"],-.3,col=r,lwd=2,length=.1); points(p["ic50"],mid,pch=21,bg="white",col=r,cex=1.5,lwd=2)
text(4.1,5.4,sprintf("两个平台的中点 %.2f cm\nIC50 = %.2f mM",mid,p["ic50"]),adj=0,col=r); rect(2.67,-.3,3.45,-.12,col=paste0(r,"66"),border=NA)
dev.off(); cat(mid,ha,xa,"\n")
k <- read.csv("cushings.csv"); y <- k$Tetrahydrocortisone; t <- factor(k$Type); R <- rank(y); cl <- c(b,g,r); nm <- c("腺瘤 a（6 人）","双侧增生 b（10 人）","癌 c（5 人）")
off <- function(v,t) ave(v,t,v,FUN=function(q) if(length(q)>1) seq(-.06,.06,length=length(q)) else 0)
dev(file.path(o[2],"fig1.png")); plot(as.numeric(t)+ave(y,t,FUN=function(q) c(-.05,.05)[rank(q,ties="first")%%2+1]),y,pch=19,cex=1.3,col=paste0(cl[t],"bb"),xlim=c(.5,3.5),ylim=c(0,56),axes=FALSE,xlab="",ylab="四氢皮质酮排出量（mg/24 h）")
axis(1,1:3,nm); axis(2,las=1); box(); m <- tapply(y,t,median); a <- tapply(y,t,mean); segments(1:3-.22,m,1:3+.22,m,lwd=3); points(1:3+.32,a,pch=5,lwd=2)
text(2.88,53.8,"53.8",adj=1,cex=.9); legend("topleft",c("一名患者","中位数","平均数"),pch=c(19,NA,5),lty=c(NA,1,NA),lwd=c(NA,3,2),col=c("grey50","black","black"),bty="n",inset=c(.02,.02)); dev.off()
dev(file.path(o[2],"fig2.png")); plot(as.numeric(t)+off(R,t),R,pch=19,cex=1.3,col=paste0(cl[t],"bb"),xlim=c(.5,3.8),ylim=c(0,22),axes=FALSE,xlab="",ylab="名次（1 = 最低，21 = 最高）")
axis(1,1:3,nm); axis(2,c(1,6,11,16,21),las=1); box(); abline(h=11,lty=3,col="grey40"); mr <- tapply(R,t,mean); segments(1:3-.22,mr,1:3+.22,mr,lwd=3); text(1:3+.26,mr,sprintf("平均名次 %.2f",mr),adj=0,cex=.9)
text(.5,11.7,"没有差别时的平均名次 11",adj=0,cex=.85,col="grey30"); dev.off()
```
