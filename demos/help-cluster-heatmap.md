# help-cluster-heatmap

- 功能说明：features/assistant/claw-cluster-heatmap.md
- 生成方式：科研助手会话场景，三轮编排的问答，回复里的 fig1.png、fig2.png 放在 Center 的 scenes/help-cluster-heatmap/。用本机构建的 Scholay 前端 06de6a541 渲染，不连线上；示例账号“林屿”是虚构用户。共 6 张：开头、第 1–3 轮对话、两张图。
- 数据：R 自带的 mtcars，取 mpg、disp、hp、drat、wt、qsec 六列，32 行。
- 结果：平均连接法，合并高度 0.296～4.022，倒数第二次 3.016；切两组 16 + 16；Ward 法相同，最长距离法有 2 款换组；不标准化时分组相同，disp 与 hp 占总方差 99.8%，12 款车的最近邻改变。
- 未应答的接口只有站点配置类读取。

计算与画图脚本（参数是场景目录）：

```r
S<-commandArgs(TRUE)[1]
v<-c("mpg","disp","hp","drat","wt","qsec"); m<-mtcars[,v]; z<-scale(m); d<-dist(z); h<-hclust(d,"average"); hc<-hclust(dist(t(z)),"average"); D<-as.matrix(d)
g<-cutree(h,2); for(l in c("complete","ward.D2")){print(l);print(table(g,cutree(hclust(d,l),2)))}
hh<-cutree(hclust(d,"complete"),2);cat("moved",names(g)[g!=hh],"\n")
hr<-hclust(dist(m),"average");gr<-cutree(hr,2);print(table(g,gr));cat("raw moved",names(g)[g!=gr],"\n");print(table(g,mtcars$cyl))
print(aggregate(m,list(g),mean));print(round(aggregate(as.data.frame(z),list(g),mean),2))
o<-h$labels[h$order];b<-which(diff(g[o])!=0);a<-o[b];c2<-o[b+1];cat(a,"|",c2,D[a,c2],"\n");print(round(z[c("Lincoln Continental","Cadillac Fleetwood",a,c2),],2));print(m[c("Lincoln Continental","Cadillac Fleetwood",a,c2),])
cat("nearest to",c2,":");print(sort(D[c2,])[2:4]);cat("nearest to",a,":");print(sort(D[a,])[2:4]);print(range(z));print(rev(h$height)[1:3])
R<-as.matrix(dist(m));cat("raw nn differs:",sum(sapply(1:32,function(i){x<-D[i,];x[i]<-Inf;y<-R[i,];y[i]<-Inf;which.min(x)!=which.min(y)})),"\n")
fam<-"PingFang SC";bl<-"#3b6ea5";rd<-"#c0504d"
pal<-colorRampPalette(c("#2f5f98","#9dbad8","#f7f7f7","#e9a9a0","#b5382f"))(101)
png(file.path(S,"fig1.png"),1500,1700,res=170,type="quartz");par(family=fam)
layout(matrix(c(4,2,3,1),2),widths=c(2.2,5),heights=c(1.1,8))
zz<-z[h$order,hc$order]
par(mar=c(4,0,0,10));image(1:6,1:32,t(pmax(pmin(zz,3),-3)),col=pal,zlim=c(-3,3),axes=FALSE,xlab="",ylab="");axis(1,1:6,colnames(zz),tick=FALSE,cex.axis=1.25);axis(4,1:32,rownames(zz),las=1,tick=FALSE,line=-.6,cex.axis=1.1)
par(mar=c(4,1,0,0));plot(as.dendrogram(h),horiz=TRUE,axes=FALSE,yaxs="i",leaflab="none",ylim=c(.5,32.5))
par(mar=c(0,0,1,10));plot(as.dendrogram(hc),axes=FALSE,xaxs="i",leaflab="none",xlim=c(.5,6.5))
par(mar=c(3.2,1.5,1.6,1.5));image(seq(-3,3,length=101),1,matrix(1:101),col=pal,axes=FALSE,xlab="",ylab="");axis(1,c(-3,0,3));mtext("标准分",3,.2,cex=.8);dev.off()
png(file.path(S,"fig2.png"),1500,1350,res=170,type="quartz");par(family=fam,mar=c(4.3,1,1,10.5))
dd<-dendrapply(as.dendrogram(h),function(n){attr(n,"edgePar")<-list(col=if(!is.null(labels(n))&&all(g[labels(n)]==g[a]))rd else if(all(g[labels(n)]==g[c2]))bl else "black",lwd=2);n})
plot(dd,horiz=TRUE,leaflab="none",xlim=c(4.3,0),ylim=c(0,34),axes=FALSE,yaxs="i");axis(1,0:4);title(xlab="合并高度（两组之间的平均距离）")
axis(4,1:32,o,las=1,tick=FALSE,line=-.6,cex.axis=.85)
abline(v=3.5,lty=2,col="grey40");text(3.47,33.1,"在 3.5 处切开：两组",adj=0,cex=.9)
i<-match(c("Lincoln Continental","Cadillac Fleetwood"),o);points(h$height[1],mean(i),pch=19,col="black");text(h$height[1]+.08,mean(i)+1.0,sprintf("最早合并 %.2f",h$height[1]),adj=1,cex=.85)
points(max(h$height),(attr(dd[[1]],"midpoint")+1+length(labels(dd[[1]]))+attr(dd[[2]],"midpoint")+1)/2,pch=19)
text(3.95,15.5,sprintf("最后合并\n%.2f",max(h$height)),adj=0,cex=.85)
dev.off()
```
