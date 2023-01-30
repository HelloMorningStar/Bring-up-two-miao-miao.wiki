安装RCLONE[原文](https://www.ljqwx.top/archives/1567)   

我们直接使用官网的安装脚本进行安装，更多安装方式可以查看 [官网说明](https://rclone.org/install/)   

<pre>
curl https://rclone.org/install.sh | sudo bash
</pre>

配置RCLONE   

安装完成后，配置一个专门连接webdav-server 的配置，详细步骤如下：   

输入 <pre>rclone config</pre>    
开始进行配置(注意看注释说明)   
<pre>
root@guaosi:~# rclone config
Current remotes:
 
e) Edit existing remote
n) New remote
d) Delete remote
r) Rename remote
c) Copy remote
s) Set configuration password
q) Quit config
 
e/n/d/r/c/s/q> n # 创建一个新的配置项，回车
 
name> aliyunwebdav # 给新的配置项取个名字，后面使用时都会通过这个名称来区分是使用哪个配置，个人喜好，回车
 
...
39 / Uptobox
   \ "uptobox"
40 / Webdav
   \ "webdav"
41 / Yandex Disk
   \ "yandex"
...
 
Storage> 40 # 使用webdav(这里是不是40取决于rclone版本，反正是使用webdav就对了)
 
Enter a string value. Press Enter for the default ("").
url> http://192.168.137.200:9090 # 填写 webdav server 的地址信息
 
...
 4 / Sharepoint with NTLM authentication, usually self-hosted or on-premises
   \ "sharepoint-ntlm"
 5 / Other site/service or software
   \ "other"
vendor> 5 # 没有阿里云盘，选个其他即可
 
Enter a string value. Press Enter for the default ("").
user> admin # 输入连接 webdav server 的账号
 
Choose an alternative below. Press Enter for the default (n).
y) Yes type in my own password
g) Generate random password
n) No leave this optional password blank (default)
y/g/n> y # 使用设定的密码
 
Enter the password:
password: admin # 输入连接 webdav server 的密码
 
Confirm the password:
password: admin # 再一次确认输入连接 webdav server 的密码
 
Enter a string value. Press Enter for the default ("").
bearer_token> # 没有，直接回车
 
Edit advanced config?
y) Yes
n) No (default)
y/n> # 以上这些信息够了。直接回车
 
--------------------
[aliyunwebdav]
type = webdav
url = http://192.168.137.200:9090
vendor = other
user = admin
pass = *** ENCRYPTED ***
--------------------
y) Yes this is OK (default)
e) Edit this remote
d) Delete this remote
y/e/d> # 确认无误，直接回车
 
Current remotes:
 
Name                 Type
====                 ====
aliyunwebdav         webdav
 
e) Edit existing remote
n) New remote
d) Delete remote
r) Rename remote
c) Copy remote
s) Set configuration password
q) Quit config
e/n/d/r/c/s/q> q # 配置完成，退出
</pre>  
  
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 1rem; font-size: 16px; font-weight: 400; line-height: 1.8; overflow-wrap: break-word; caret-color: rgb(82, 95, 127); color: rgb(82, 95, 127); font-family: &quot;Open Sans&quot;, -apple-system, system-ui, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, SimSun, sans-serif; font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">输入命令</p><pre id="GPA6bCmJpJtTNpPgVff1HsKHUPwVhGGZ" class="hljs-codeblock hljs-hide-linenumber" style="box-sizing: border-box; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 14px; overflow: visible; margin-top: 0px; margin-bottom: 1rem; display: block; color: rgb(33, 37, 41); position: relative; tab-size: 4; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: left; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="hljs nginx" hljs-codeblock-inner="" style="box-sizing: border-box; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 16px; word-break: normal; color: rgb(248, 248, 248); display: block; overflow-x: auto; padding: 55px 20px 22px; background-color: rgb(0, 0, 0); line-height: 1.5; border-radius: 8px; box-shadow: rgba(0, 0, 0, 0.2) 0px 5px 20px; margin-top: 15px !important; margin-bottom: 15px !important;">

  | rclone ls aliyunwebdav:/
-- | --


</code><div class="hljs-control hljs-title" style="box-sizing: border-box; color: rgb(137, 189, 255); position: absolute; top: 16px; right: 20px; opacity: 0; transition: all 0.2s ease 0s; white-space: nowrap;"><div class="hljs-control-btn hljs-control-toggle-linenumber" tooltip-hide-linenumber="隐藏行号" tooltip-show-linenumber="显示行号" style="box-sizing: border-box; display: inline-block; opacity: 0.8; transition: all 0.2s ease 0s; cursor: pointer; margin-left: 15px; width: 12px; position: relative;"><i class="fa fa-list" style="box-sizing: border-box; display: inline-block; font-style: normal !important; font-variant-caps: normal !important; font-weight: normal !important; font-stretch: normal !important; line-height: 1 !important; font-family: FontAwesome !important; font-size: 14px !important; text-rendering: auto; -webkit-font-smoothing: antialiased;"></i></div><span class="Apple-converted-space"> </span><div class="hljs-control-btn hljs-control-toggle-break-line" tooltip-enable-breakline="开启折行" tooltip-disable-breakline="关闭折行" style="box-sizing: border-box; display: inline-block; opacity: 0.8; transition: all 0.2s ease 0s; cursor: pointer; margin-left: 15px; width: 12px; position: relative;"><i class="fa fa-align-left" style="box-sizing: border-box; display: inline-block; font-style: normal !important; font-variant-caps: normal !important; font-weight: normal !important; font-stretch: normal !important; line-height: 1 !important; font-family: FontAwesome !important; font-size: 14px !important; text-rendering: auto; -webkit-font-smoothing: antialiased;"></i></div><span class="Apple-converted-space"> </span><div class="hljs-control-btn hljs-control-copy" id="copy_btn_r4eoedknty8lMf5sYi2eE9an7ufHtKaA" tooltip="复制" style="box-sizing: border-box; display: inline-block; opacity: 0.8; transition: all 0.2s ease 0s; cursor: pointer; margin-left: 15px; width: 12px; position: relative;"><i class="fa fa-clipboard" style="box-sizing: border-box; display: inline-block; font-style: normal !important; font-variant-caps: normal !important; font-weight: normal !important; font-stretch: normal !important; line-height: 1 !important; font-family: FontAwesome !important; font-size: 14px !important; text-rendering: auto; -webkit-font-smoothing: antialiased;"></i></div><span class="Apple-converted-space"> </span><div class="hljs-control-btn hljs-control-fullscreen" tooltip-fullscreen="全屏" tooltip-exit-fullscreen="退出全屏" style="box-sizing: border-box; display: inline-block; opacity: 0.8; transition: all 0.2s ease 0s; cursor: pointer; margin-left: 15px; width: 12px; position: relative;"><i class="fa fa-arrows-alt" style="box-sizing: border-box; display: inline-block; font-style: normal !important; font-variant-caps: normal !important; font-weight: normal !important; font-stretch: normal !important; line-height: 1 !important; font-family: FontAwesome !important; font-size: 14px !important; text-rendering: auto; -webkit-font-smoothing: antialiased;"></i></div></div></pre><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 1rem; font-size: 16px; font-weight: 400; line-height: 1.8; overflow-wrap: break-word; caret-color: rgb(82, 95, 127); color: rgb(82, 95, 127); font-family: &quot;Open Sans&quot;, -apple-system, system-ui, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, SimSun, sans-serif; font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">查看是否会列出网盘下的文件列表，会则表示配置无误了。</p>
<h4 id="header-id-15" style="box-sizing: border-box; margin-top: 3rem; margin-bottom: 15px; font-family: &quot;Open Sans&quot;, -apple-system, system-ui, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, SimSun, sans-serif; font-weight: 600; line-height: 1.5; color: rgb(50, 50, 93); font-size: 18px; font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">RCLONE常用命令</h4><h5 id="header-id-16" style="box-sizing: border-box; margin-top: 3rem; margin-bottom: 15px; font-family: &quot;Open Sans&quot;, -apple-system, system-ui, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, SimSun, sans-serif; font-weight: 600; line-height: 1.5; color: rgb(50, 50, 93); font-size: 15px; font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">文件上传</h5><pre id="XGZPFI1IdeOpqo0I9DfCNYPXESyv3A3g" class="hljs-codeblock hljs-hide-linenumber" style="box-sizing: border-box; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 14px; overflow: visible; margin-top: 0px; margin-bottom: 1rem; display: block; color: rgb(33, 37, 41); position: relative; tab-size: 4; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: left; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="hljs nginx" hljs-codeblock-inner="" style="box-sizing: border-box; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 16px; word-break: normal; color: rgb(248, 248, 248); display: block; overflow-x: auto; padding: 55px 20px 22px; background-color: rgb(0, 0, 0); line-height: 1.5; border-radius: 8px; box-shadow: rgba(0, 0, 0, 0.2) 0px 5px 20px; margin-top: 15px !important; margin-bottom: 15px !important;">

  | # 将本地的 /home/file 文件上传到阿里云盘的 webdav_test 目录下
-- | --
  | rclone copy /home/file aliyunwebdav:/webdav_test

<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 1rem; font-size: 16px; font-weight: 400; line-height: 1.8; overflow-wrap: break-word; caret-color: rgb(82, 95, 127); color: rgb(82, 95, 127); font-family: &quot;Open Sans&quot;, -apple-system, system-ui, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, SimSun, sans-serif; font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">另外，该命令会阻塞命令窗口，所以另外启动一个窗口进入<code style="box-sizing: border-box; font-family: Consolas, Menlo, Monaco, &quot;Andale Mono WT&quot;, &quot;Andale Mono&quot;, &quot;Lucida Console&quot;, &quot;Lucida Sans Typewriter&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Liberation Mono&quot;, &quot;Nimbus Mono L&quot;, &quot;Courier New&quot;, Courier, monospace; font-size: 14px; word-break: break-word; color: rgb(94, 102, 135); background-color: rgb(245, 247, 255); direction: ltr; border-radius: 3px; padding: 2px 5px;">/usr/local/webdav_test</code><span class="Apple-converted-space"> </span>查看是否能看到云盘里的文件。此外，如果我们关闭了先前执行挂载命令的窗口，那么挂载就会自动解挂退出，并且如果我们想开机时自动进行云盘挂载，也需要重新手动跑命令，不够方便。所以，我们可以借助Linux的<code style="box-sizing: border-box; font-family: Consolas, Menlo, Monaco, &quot;Andale Mono WT&quot;, &quot;Andale Mono&quot;, &quot;Lucida Console&quot;, &quot;Lucida Sans Typewriter&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Liberation Mono&quot;, &quot;Nimbus Mono L&quot;, &quot;Courier New&quot;, Courier, monospace; font-size: 14px; word-break: break-word; color: rgb(94, 102, 135); background-color: rgb(245, 247, 255); direction: ltr; border-radius: 3px; padding: 2px 5px;">systemd</code><span class="Apple-converted-space"> </span>将命令服务化来进行管理。</p><pre id="gDulvfljw2TvJepcE11xU9yld3UOaWof" class="hljs-codeblock hljs-hide-linenumber" style="box-sizing: border-box; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 14px; overflow: visible; margin-top: 0px; margin-bottom: 1rem; display: block; color: rgb(33, 37, 41); position: relative; tab-size: 4; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: left; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="hljs bash" hljs-codeblock-inner="" style="box-sizing: border-box; font-family: SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 16px; word-break: normal; color: rgb(248, 248, 248); display: block; overflow-x: auto; padding: 55px 20px 22px; background-color: rgb(0, 0, 0); line-height: 1.5; border-radius: 8px; box-shadow: rgba(0, 0, 0, 0.2) 0px 5px 20px; margin-top: 15px !important; margin-bottom: 15px !important;">

  | 挂载报错处理：
-- | --
  | 解决方法：
  | rclone mount报错
  |  
  | 报错内容如下：
  | Fatal error: failed to mount FUSE fs: fusermount: exec: "fusermount": executable file not found in $PATH
  |  
  | Centos解决办法：
  | yum install fuse
  |  
  | Debian/Ubuntu解决办法：
  | apt-get install fuse
  | 安装完fuse后，再次执行挂载命令进行挂载

</code><div class="hljs-control hljs-title" style="box-sizing: border-box; color: rgb(137, 189, 255); position: absolute; top: 16px; right: 20px; opacity: 0; transition: all 0.2s ease 0s; white-space: nowrap;"><div class="hljs-control-btn hljs-control-toggle-linenumber" tooltip-hide-linenumber="隐藏行号" tooltip-show-linenumber="显示行号" style="box-sizing: border-box; display: inline-block; opacity: 0.8; transition: all 0.2s ease 0s; cursor: pointer; margin-left: 15px; width: 12px; position: relative;"><i class="fa fa-list" style="box-sizing: border-box; display: inline-block; font-style: normal !important; font-variant-caps: normal !important; font-weight: normal !important; font-stretch: normal !important; line-height: 1 !important; font-family: FontAwesome !important; font-size: 14px !important; text-rendering: auto; -webkit-font-smoothing: antialiased;"></i></div><span class="Apple-converted-space"> </span><div class="hljs-control-btn hljs-control-toggle-break-line" tooltip-enable-breakline="开启折行" tooltip-disable-breakline="关闭折行" style="box-sizing: border-box; display: inline-block; opacity: 0.8; transition: all 0.2s ease 0s; cursor: pointer; margin-left: 15px; width: 12px; position: relative;"><i class="fa fa-align-left" style="box-sizing: border-box; display: inline-block; font-style: normal !important; font-variant-caps: normal !important; font-weight: normal !important; font-stretch: normal !important; line-height: 1 !important; font-family: FontAwesome !important; font-size: 14px !important; text-rendering: auto; -webkit-font-smoothing: antialiased;"></i></div><span class="Apple-converted-space"> </span><div class="hljs-control-btn hljs-control-copy" id="copy_btn_oFH94C2zuAktcI0FcVuVRhhd8xo9NyFB" tooltip="复制" style="box-sizing: border-box; display: inline-block; opacity: 0.8; transition: all 0.2s ease 0s; cursor: pointer; margin-left: 15px; width: 12px; position: relative;"><i class="fa fa-clipboard" style="box-sizing: border-box; display: inline-block; font-style: normal !important; font-variant-caps: normal !important; font-weight: normal !important; font-stretch: normal !important; line-height: 1 !important; font-family: FontAwesome !important; font-size: 14px !important; text-rendering: auto; -webkit-font-smoothing: antialiased;"></i></div><span class="Apple-converted-space"> </span><div class="hljs-control-btn hljs-control-fullscreen" tooltip-fullscreen="全屏" tooltip-exit-fullscreen="退出全屏" style="box-sizing: border-box; display: inline-block; opacity: 0.8; transition: all 0.2s ease 0s; cursor: pointer; margin-left: 15px; width: 12px; position: relative;"><i class="fa fa-arrows-alt" style="box-sizing: border-box; display: inline-block; font-style: normal !important; font-variant-caps: normal !important; font-weight: normal !important; font-stretch: normal !important; line-height: 1 !important; font-family: FontAwesome !important; font-size: 14px !important; text-rendering: auto; -webkit-font-smoothing: antialiased;"></i></div></div></pre><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 1rem; font-size: 16px; font-weight: 400; line-height: 1.8; overflow-wrap: break-word; caret-color: rgb(82, 95, 127); color: rgb(82, 95, 127); font-family: &quot;Open Sans&quot;, -apple-system, system-ui, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;PingFang SC&quot;, &quot;Hiragino Sans GB&quot;, &quot;Microsoft YaHei&quot;, SimSun, sans-serif; font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">好啦，这样就可以安心的跟小姐姐们玩耍啦~</p>
<pre>
服务化

创建system的service

vim /etc/systemd/system/rclone.service

内容如下

[Unit]
Description=Rclone
After=network-online.target
[Service]
Type=simple
ExecStart=rclone mount aliyunwebdav:/webdav_test /usr/local/webdav_test --cache-dir /tmp --allow-other --vfs-cache-mode writes --allow-non-empty
Restart=on-abort
User=root
[Install]
WantedBy=default.target

保存退出后，启动服务

systemctl start rclone

设置开机启动

systemctl enable rclone

其它操作命令

# 重启
systemctl restart rclone
 
# 停止
systemctl stop rclone
 
# 状态
systemctl status rclone

</pre>