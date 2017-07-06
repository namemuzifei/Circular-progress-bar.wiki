Welcome to the Circular-progress-bar wiki!
1）引入zepto.js和jquery.classyloader.js

     <script src="js/zepto.js"></script>
     <script src="js/jquery.classyloader.js"></script>

（2）修改源码：jquery.classyloader.js
 
把原来传入的实参jquery改成Zepto


(3)添加html结构。加一个canvas
     <div class="circle">
	<canvas class="loader" data-number="30" width="" height=""></canvas>
     </div>
