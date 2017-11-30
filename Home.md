Welcome to the weixindeshangla123 wiki!
Q!北京信息科技大学课程报告
报告题目：开源项目建设发布
课程名称：开源软件开发
任课教师：李宁
姓名：丁琳
学号：2016011441
学院专业：计算机大类


报告要求
建立一个开源软件项目，并在项目托管平台Github上注册。

报告内容包括以下方面:

•	项目计划(人员、流程、版本、开发、用户、推广)
•	网站建设与Wiki
•	代码库建设与配置管理 
•	缺陷追踪系统
•	编程开发
•	文档编制 

报告篇幅为3000字左右。格式清晰完整，标点正确，无错别字。


项目计划
以下各项均为必填
名称

微信小程序实现--列表的上拉刷新和上拉加载

功能
微信是腾讯公司于2011年1月21日推出的一个为智能终端提供即使服务服务的免费应用程序，微信支持跨通信运营商、跨操作系统平台通过网络快速发送免费（需消耗少量网络流量）语音短信、视频、图片和文字，同时，也可以使用通过共享流媒体内容的资料和基于位置的社交插件“摇一摇”、“漂流瓶”、“朋友圈”、”公众平台“、”语音记事本“等服务插件。
在这些功能中，消息列表、朋友圈都需要上拉下拉进行浏览，快速方便的操作就显得尤为重要。就消息列表来说，信息的及时更新十分钟重要，但是怎样在被已读信息淹没的列表中，快速的找到未读消息呢？由此问题开发了一个小程序，其功能包含了上拉可刷新，使其自动筛选出未读的消息置顶。
微信除了聊天功能外，还有一项重要的功能就是朋友圈。假设你在浏览朋友圈中，你的朋友发了新的动态，怎样快速的加载出来呢？如果返回到上一步界面再点进去，这种操作虽然可行，但是会为客户端的体验大打折扣，因此小程序包含了上拉可加载功能，使其自动加载更新动态。
人员
丁琳

开发流程
选择适合的组件
固定高度
选定缩放模式
<loading hidden="{{hidden}}" bind-change="loadingChange">
    加载中...
  </loading>  
 <scroll-view scroll-y="true" style="height: 100%;" bindscrolltolower="loadMore" bindscrolltoup-per="refesh">
      <view wx:if="{{hasRefesh}}" style="display: flex;flex-direction: row;align-items: center;align-self: center;justify-content: center;">
      <icon type="waiting" size="45"/><text>刷新中...</text></view>
      <view wx:else  style="display:none" ><text></text></view>
  <view class="lll"  wx:for="{{list}}" wx:for-item="item" bindtap="bindViewTap" 
         data-title="{{item.title}}" >
      <image style=" width: 50px;height: 50px;margin: 20rpx;" src="{{item.firstImg}}"   ></image>
      <view  class="eee" > 
       <view style="margin:5px;font-size:8px"> 标题:{{item.title}}</view>
       <view style="margin:5px;color:red;font-size:6px"> 来源:{{item.source}}</view>
       </view>
</view>
<view class="tips1">
      <view wx:if="{{hasMore}}" style="display: flex;flex-direction: row;align-items: center;align-self: center;justify-content: center;">
      <icon type="waiting" size="45"/><text>玩命的加载中...</text></view>
      <view wx:else><text>没有更多内容了</text></view>
    </view>
 </scroll-view>


var network_util = re-quire('../../utils/network_util.js');
var json_util = require('../../utils/json_util.js');
Page({
  data:{
    // text:"这是一个页面"
    list:[],
     dd:'',
     hidden:false,
     page: 1,
     size: 20,
     hasMore:true,
     hasRefesh:false
  },
  onLoad:function(options){
    var that = this;
    var url = 'http://v.juhe.cn/weixin/query?key=f16af393a63364b729fd81ed9fdd4b7d&pno=1&ps=10';
    network_util._get(url,
    function(res){
    that.setData({
       list:res.data.result.list,
       hidden: true,
    });
    },function(res){
     console.log(res);
 });
  },
  onReady:function(){
    // 页面渲染完成
  },
  onShow:function(){
    // 页面显示
  },
  onHide:function(){
    // 页面隐藏
  },
  onUnload:function(){
    // 页面关闭
  },
   //点击事件处理
  bindViewTap: function(e) {
    console.log(e.currentTarget.dataset.title);
  },
  //加载更多
  loadMore: function(e) {
     var that = this;
    that.setData({
    hasRefesh:true,});
    if (!this.data.hasMore) return
    var url = 'http://v.juhe.cn/weixin/query?key=f16af393a63364b729fd81ed9fdd4b7d&pno='+(++that.data.page)+'&ps=10';
    network_util._get(url,
    function(res){
    that.setData({
       list: that.data.list.concat(res.data.result.list),
       hidden: true,
       hasRefesh:false,
    });
    },function(res){
     console.log(res);
  })
},
//刷新处理
refesh: function(e) {
 var that = this;
 that.setData({
    hasRefesh:true,
 });
    var url = 'http://v.juhe.cn/weixin/query?key=f16af393a63364b729fd81ed9fdd4b7d&pno=1&ps=10';
    network_util._get(url,
    function(res){
    that.setData({
      list:res.data.result.list,
       hidden: true,
       page:1,
       hasRefesh:false,
    });
    },function(res){
     console.log(res);
 })
},
})
版本计划

做版本计划主要有以下4种原因。
1、尽快上线，尽快市场验证，防止出现闷着头做产品的现象。 
2、把控整个项目的进度，防止出现项目产品无限延期的情况
3、控制产品的生命周期，防止所有的版本功能同一时间上线
4、把控推广节奏
先开发一个1.0测试版本用来调查客户端的使用效果
根据用户评价修改不足，比如卡顿、加载刷新不出来等问题，2.0加强版。
开发计划
项目计划开发是指通过使用项目其他专项计划过程所生成的结果(即项目的各种专项计划)，运用整合和综合平衡的方法，制定出用于指导项目实施和管理的整合性、综合性、全局性、协调统一的整合计划文件。

项目计划的开发是用其他计划程序的输出，创建一个内容充实、结构紧凑的文件，使它能够引导项目计划的实施和控制。这个过程几乎经常重复几次。
最初的草案可能包括一般性的方法并没有时间期限，而最终计划则要反映具体的方法和有明确的时间期限。
这个项目计划用于如下几个方面：
(1)引导项目的实施。
(2)编制项目规划的设想。
(3)记录项目计划讨论好的有关任选事宜。
(4)促进项目参与者之间的沟通。
(5)确定主要的管理问题如内容、范围和时间等。
(6)为进一步提高测量和控制项目的水平提供一个标准。


用户管理

用户管理是IPTV系统中不可或缺的一部分。通常，用户管理[1]  主要涉及两方面：IPTV系统终端用户的管理、IPTV系统系统维护人员的管理。
对IPTV系统的系统维护人员的管理是保证系统安全的一项措施，以控制系统维护人员对系统的使用、防止系统维护人员对系统的越权使用或误操作。系统维护人员若想对系统进行操作，必须首先通过系统的鉴权认证和操作授权，即系统需要确认登陆者是合法的，而且具有行使操作的权利才允许登陆者在系统上执行操作。通常，运营商把登陆IPTV系统对系统进行操作维护的系统维护人员也称为用户，但这里的用户和上节里提到的终端用户并不是同一个概念，这里的用户确切的说指的是系统的操作员或管理员。
这里提到的用户的管理通常涉及角色管理、角色组管理、用户管理和用户组管理。权限被赋予在角色上，角色可以赋予给某个用户，这样该用户就拥有了该角色所具备的权限。多个相似角色形成一个角色组（以便管理），多个相似用户形成一个用户组（以便管理）。通常情况下，系统在开通之初，会生成一个拥有最大权限的用户，其他用户由该用户创建。待系统开通之后，该用户即归隐山林，因为它的权限太大，容易引起误操作等，只有在紧急的、非常有必要的情况下才请其出山，否则日常操作均由其他具有限制权限的操作员来完成。操作员权限的限制，可以通过分权分域方式来实现，即不同地域的操作员分配不同的权限，便于细化管理。

推广
小程序没有“粉丝关注”的功能，这点倒和APP相同。只是APP能够定期推送，小程序就做不到了。
不过，想必运营者可以通过小程序获取用户信息，比如用户的电话号码。如此一来，你可以在活动期间向用户进行短信推送。
另外，有无粉丝关注是小程序和订阅号/服务号的一个显著区别。小程序虽然不能得到粉丝，但相应的订阅号/服务号可以凭借粉丝基数，为其导入流量。
以前大家会将订阅号/服务号的流量导入APP，但新用户打开链接后可能需要先进行注册。有了小程序，应该能够和双号更好的衔接，方便用户。
既然小程序不能获取粉丝，也就没有文章推送的对象了。但如我上面所说，别忘了你的手里还有订阅号/服务号，它们才是公众号推广的最有效渠道。
我相信双号可以与小程序绑定，那么结果便是：一个主要负责推广，一个专心负责用户体验。因此，各位还是要把推广重心放到双号上。
我在想，既然有了小程序，那么服务号的存在价值还剩几何？一直有传言说，服务号将并入到订阅号当中。等到小程序上线之后，也许这件事情会真的成为现实。
和APP STORE不同，小程序没有所谓的小程序商店，也就不能起到“推荐相关小程序”的作用。不过龙哥也说了，企业可以通过摆放二维码的形式来达到目的。
这个办法真是一箭双雕，既能让企业心甘情愿的在线下免费给微信打广告（微信虽然已有几亿用户，但它也有对手，打打广告是有好处的），还告诉了大家另外一个推广办法：地推。
现在人们对各种网络营销手段基本免疫，地推不失为推广的一个好办法，只要选对了地推的时间地点，就等于拥有了目标人群，接下来就是吸引目标人群来扫码。
许可证
中华人民共和国电信与信息服务业务经营许可证（简称：ICP许可证）是指一般性经营性网站的主办者向当地区县申请的证书证明，即《中华人民共和国电信与信息服务业务经营许可证》。
经营性ICP，经营的内容主要是网上广告、有偿提供特定信息内容、电子商务及其它网上应用服务。
国家对经营性ICP实行许可证制度。规定各公司网站必须办理ICP许可证。ICP许可证由各地通信管理部门核发。
互联网信息服务业务经营许可证，既ICP经营许可证。根据中华人民共和国国务院令第291号《中华人民共和国电信条例》、第292号《互联网信息服务管理办法》[1]  ，国家对提供互联网信息服务的ICP实行许可证制度。从而，ICP证成为网站经营的许可证，经营性网站必须办理ICP证，否则就属于非法经营。因此，办理ICP证是企业网站合法经营的需要。ICP许可证由各地通信管理部门核发。


项目文档
INSTALL

配置、编译和安装该项目的说明信息，请在此填写，并填写到代码仓库中的对应文件。


install=[drive:][path]filename[command-parameters]
scroll-y bindscrolltouppen bindscrolltolower
FAQ

关于本项目的纯文本格式的常见问题解答，请在此填写，并填写到代码仓库中的对应文件。

FAQ有三种含义：1. 常见的问题项目与对应问题的解答；2、良好平均品质；3、FAQ检索系统。
NEWS
本项目最近的一些新闻和进展状况。
无需在此填写，如有内容填写到代码仓库中。（必须有此文件）
TAGS
无需在此填写，如有内容填写到代码仓库中。（必须有此文件）
CREDITS
本项目所有贡献者的列表。
无需在此填写，如有内容填写到代码仓库中。（必须有此文件）
HISTORY
本项目的历史发展演变记录。
无需在此填写，如有内容填写到代码仓库中。（必须有此文件）
COPYING
指出本项目采用的许可证条款(通常采用GNU GPL) 。
无需在此填写，如有内容填写到代码仓库中。（必须有此文件）

LICENS
本项目的许可证条款文件。
无需在此填写，内容填写到代码仓库中。（必须有此文件及文件内容）

MANIFEST
本项目的所有文件列表。
无需在此填写，内容填写到代码仓库中。（必须有此文件及文件内容）



项目开发
选择一个熟悉的语言开发项目。参考课堂派上提供的范例。

遵守课程讲义中的注意点：

•	按规则命名事物
•	注重编码风格
•	选好工具、语言和平台 
•	写好文档
•	做好发布前的准备

本部分无需填写。代码直接提交到代码仓库。


项目发布
注册Github账号。建立Github代码仓库。将项目发布到Github。
发布项目文档。请使用Markdown格式的文本文件发布到在Github仓库中，也可以用ReadtheDocs（可选）。

参考教程：

知乎 怎样使用 GitHub？
https://www.zhihu.com/question/20070065

git - 简明指南
http://rogerdudler.github.io/git-guide/index.zh.html

使用ReadtheDocs托管文档（可选）
https://www.xncoding.com/2017/01/22/fullstack/readthedoc.html

请在以下填写你发布后的github项目地址（必须）及ReadtheDocs地址（非必须），项目必须为公开项目。

Github
ReadtheDocs

参考文献
请列出本报告参考的资料来源。
 

