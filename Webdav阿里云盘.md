<pre>
浏览器获取refreshToken
列表项先通过浏览器（建议chrome）打开阿里云盘官网并登录：www.aliyundrive.com (opens new window)
列表项登录成功后，按F12打开开发者工具，点击Console，输入以下代码，并回车
JSON.parse(window.localStorage.getItem("token"))["refresh_token"];
控制台输出的一串字符就是你的refreshToken啦
</pre>

使用docker创建阿里云盘的Webdav服务

<pre>
docker-compose运行

version: '3.3'
services:
  aliyundrive-webdav:
    container_name: aliyundrive-webdav
    restart: unless-stopped
    ports:
      - '8080:8080'
    environment:
      - REFRESH_TOKEN='your refresh token'
      - WEBDAV_AUTH_USER=admin
      - WEBDAV_AUTH_PASSWORD=admin
    image: messense/aliyundrive-webdav


</pre>