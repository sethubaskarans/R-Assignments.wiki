> mat<-matrix(1:10,nrow=10,ncol=10)
> mean<-c()
> a<-Sys.time()
> for(i in 1:ncol(mat)){
+   mean<-c(mean,mean(mat[,i]))
+ }
> timetaken1<-Sys.time()-a
> timetaken1
Time difference of 0.2120099 secs
> a<-Sys.time()
> s<-c()
> for(i in 1:nrow(mat)){
+   s<-c(s,as.numeric(sum(mat[,i])))
+ }
> timetake2<-Sys.time()-a
> timetake2
Time difference of 0.3520131 secs
> mat<-matrix(1:10,nrow=10,ncol=10)
> mean<-c()
> a<-Sys.time()
> for(i in 1:ncol(mat)){
+   mean<-c(mean,mean(mat[,i]))
+ }
> timetaken1<-Sys.time()-a
> timetaken1
Time difference of 0.219676 secs
> a<-Sys.time()
> s<-c()
> for(i in 1:nrow(mat)){
+   s<-c(s,as.numeric(sum(mat[,i])))
+ }
> timetake2<-Sys.time()-a
> timetake2
Time difference of 0.323009 secs
> mat1<-matrix(1:10,nrow=10,ncol=10)
> a1<-Sys.time()
> mean1<-apply(mat1,2,median)
> timetaken3<-Sys.time()-a1
> timetaken3
Time difference of 0.1060061 secs
> 