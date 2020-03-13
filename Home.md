<p>搭建 V2Ray 看这篇文章就够了！这是完完全全为小白准备的 V2Ray 搭建教程，详细的图文教程确保你可以百分百成功搭建 V2Ray 使用。</p>
<h2 id="user-content-前言">
<a id="user-content-前言" class="anchor" href="#%E5%89%8D%E8%A8%80" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>前言</h2>
<p>此 V2Ray 教程完完全全是为小白准备的，从购买 VPS 到使用 SSH 登录并使用 V2Ray 一键安装脚本配置 V2Ray，详细的图文教程确保你可以百分百成功搭建 V2Ray 使用，哪怕你只是一个小白。<br>
由于 V2Ray 的配置对于小白来说是非常不友好的，所以此 V2Ray 教程的 V2Ray 服务器端配置将会使用我本人撰写的 <a href="https://github.com/233boy/v2ray/wiki/V2Ray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC">V2Ray 一键安装脚本</a>，这是一个对小白友好的 V2Ray 一键脚本，简化 V2Ray 安装和部署，并且自动开启 BBR 优化，当然你也可以手动打开 BBR 来优化 V2Ray，也可以选择使用锐速来 优化 V2Ray。</p>
<h2 id="user-content-v2ray-简介">
<a id="user-content-v2ray-简介" class="anchor" href="#v2ray-%E7%AE%80%E4%BB%8B" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>V2Ray 简介</h2>
<p>官网：<a href="https://www.v2ray.com" rel="nofollow">https://www.v2ray.com</a></p>
<p><a href="https://www.v2ray.com/" rel="nofollow">V2Ray(Project V)</a> 相对于 Shadowsocks，V2Ray 更像全能选手，拥有更多可选择的协议 / 传输载体 (Socks、HTTP、TLS、TCP、mKCP、WebSocket )，还有强大的路由功能，不仅仅于此，它亦包含 Shadowsocks 组件，你只需要安装 V2Ray，你就可以使用所有的 V2Ray 相关的特性包括使用 Shadowsocks，由于 V2Ray 是使用 GO 语言所撰写的，天生的平台部署优势，下载即可使用，当然啦，由于 V2Ray 的配置相对来说是很繁琐的，毫无夸张的说，但是有了本人所写的 <a href="https://github.com/233boy/v2ray/wiki/V2Ray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC">V2Ray 一键安装脚本</a> 加持下，使用 V2Ray 便会显得轻松多了。</p>
<h2 id="user-content-备注">
<a id="user-content-备注" class="anchor" href="#%E5%A4%87%E6%B3%A8" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>备注</h2>
<p>总结一下此文章的大致流程，此 V2Ray 教程可百分百帮助你搭建 V2Ray 使用。哪怕你只是一个小白。</p>
<ul>
<li>购买一个 VPS<br>
想要搭建 V2Ray，就必须要拥有一台 VPS。<br>
</li>
<li>获取 VPS 信息<br>
我们必须要知道 VPS IP 地址，root 用户密码，SSH 端口<br>
</li>
<li>安装 Xshell<br>
Xshell 是一个 SSH 客户端，要登录 VPS，当然需要 SSH 客户端<br>
</li>
<li>登录 VPS<br>
使用 Xshell 配置 VPS SSH 信息，然后登录<br>
</li>
<li>安装 V2Ray<br>
安装过程你可以随意选择你喜欢的传输协议或者配置 Shadowsocks<br>
</li>
<li>V2Ray 安装完成<br>
此时你可以使用客户端配置 V2Ray 使用了<br>
</li>
<li>V2Ray 高级玩法<br>
配置 WebSocket + TLS ， HTTP/2 ， mKCP 等<br>
<br>
</li>
</ul>
<h2 id="user-content-购买一个vps">
<a id="user-content-购买一个vps" class="anchor" href="#%E8%B4%AD%E4%B9%B0%E4%B8%80%E4%B8%AAvps" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>购买一个VPS</h2>
<p>想要搭建 V2Ray， 拥有一个 VPS 是必需的。<br>
我们推荐使用：<a href="https://on.affpass.com/go/bwg" rel="nofollow">搬瓦工（Bandwagon Host）</a> VPS 来搭建 V2Ray，搬瓦工是一个对中国用户极度友好的 VPS 商家，有香港，CN2 GIA 等线路，支持支付宝付款，当然也是支持退款的！</p>
<blockquote>
<p>备注：按住 Ctrl + 单击， 即可在新窗口打开链接</p>
</blockquote>
<p>推荐购买的搬瓦工套餐如下</p>
<table>
<thead>
<tr>
<th align="center">线路</th>
<th align="center">CPU</th>
<th align="center">内存</th>
<th align="center">硬盘</th>
<th align="center">带宽</th>
<th align="center">流量</th>
<th align="center">价格</th>
<th align="center">链接</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">香港</td>
<td align="center">2 核</td>
<td align="center">2048 MB</td>
<td align="center">40 GB</td>
<td align="center">1 G</td>
<td align="center">500GB / 月</td>
<td align="center"><strong>$89.99 / 月</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/95" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">香港</td>
<td align="center">4 核</td>
<td align="center">4096 MB</td>
<td align="center">80 GB</td>
<td align="center">1 G</td>
<td align="center">1000GB / 月</td>
<td align="center">$155.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/96" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">香港</td>
<td align="center">6 核</td>
<td align="center">8192 MB</td>
<td align="center">160 GB</td>
<td align="center">1 G</td>
<td align="center">2000GB / 月</td>
<td align="center">$299.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/97" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">香港</td>
<td align="center">8 核</td>
<td align="center">16384 MB</td>
<td align="center">320 GB</td>
<td align="center">1 G</td>
<td align="center">4000GB / 月</td>
<td align="center">$589.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/98" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">2 核</td>
<td align="center">1 GB</td>
<td align="center">20 GB</td>
<td align="center"><strong>2.5 G</strong></td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$65.99 / 半年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/87" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">3 核</td>
<td align="center">2 GB</td>
<td align="center">40 GB</td>
<td align="center"><strong>2.5 G</strong></td>
<td align="center">2000GB / 月</td>
<td align="center">$69.99 / 季</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/88" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">4 核</td>
<td align="center">4 GB</td>
<td align="center">80 GB</td>
<td align="center"><strong>2.5 G</strong></td>
<td align="center">3000GB / 月</td>
<td align="center">$49.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/89" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">6 核</td>
<td align="center">8 GB</td>
<td align="center">160 GB</td>
<td align="center"><strong>5 G</strong></td>
<td align="center">5000GB / 月</td>
<td align="center">$75.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/90" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">8 核</td>
<td align="center">16 GB</td>
<td align="center">320 GB</td>
<td align="center"><strong>5 G</strong></td>
<td align="center">8000GB / 月</td>
<td align="center">$139.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/91" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">10 核</td>
<td align="center">32 GB</td>
<td align="center">640 GB</td>
<td align="center"><strong>10 G</strong></td>
<td align="center">10000GB / 月</td>
<td align="center">$249.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/92" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">12 核</td>
<td align="center">64 GB</td>
<td align="center">1280 GB</td>
<td align="center"><strong>10 G</strong></td>
<td align="center">12000GB / 月</td>
<td align="center">$479.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/93" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">1 核</td>
<td align="center">512 MB</td>
<td align="center">10 GB</td>
<td align="center">1 G</td>
<td align="center">300GB / 月</td>
<td align="center"><strong>$39.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/71" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">1 核</td>
<td align="center">512 MB</td>
<td align="center">10 GB</td>
<td align="center">1 G</td>
<td align="center">500GB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/94" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">2 核</td>
<td align="center">1024 MB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$25.99 / 季</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/72" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">3 核</td>
<td align="center">2048 MB</td>
<td align="center">40 GB</td>
<td align="center">1 G</td>
<td align="center">2000GB / 月</td>
<td align="center">$51.99 / 季</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/73" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">4 核</td>
<td align="center">4096 MB</td>
<td align="center">80 GB</td>
<td align="center">1 G</td>
<td align="center">3000GB / 月</td>
<td align="center">$32.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/74" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">6 核</td>
<td align="center">8GB</td>
<td align="center">160 GB</td>
<td align="center">1 G</td>
<td align="center">5000GB / 月</td>
<td align="center">$62.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/75" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">8 核</td>
<td align="center">16GB</td>
<td align="center">320 GB</td>
<td align="center">1 G</td>
<td align="center">8000GB / 月</td>
<td align="center">$119.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/76" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">1 核</td>
<td align="center">1024 MB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/57" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">1 核</td>
<td align="center">2048 MB</td>
<td align="center">40 GB</td>
<td align="center">1 G</td>
<td align="center">2000GB / 月</td>
<td align="center">$52.99 / 半年</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/58" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">2 核</td>
<td align="center">4096 MB</td>
<td align="center">80 GB</td>
<td align="center">1 G</td>
<td align="center">3000GB / 月</td>
<td align="center">$59.99 / 季</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/59" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">2 核</td>
<td align="center">8 GB</td>
<td align="center">160 GB</td>
<td align="center">1 G</td>
<td align="center">5000GB / 月</td>
<td align="center">$39.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/67" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">3 核</td>
<td align="center">16 GB</td>
<td align="center">320 GB</td>
<td align="center">1 G</td>
<td align="center">8000GB / 月</td>
<td align="center">$79.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/68" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">2 核</td>
<td align="center">1024 MB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">1 TB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/44" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">3 核</td>
<td align="center">2 GB</td>
<td align="center">40 GB</td>
<td align="center">1 G</td>
<td align="center">2 TB / 月</td>
<td align="center">$52.99 / 半年</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/45" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">4 核</td>
<td align="center">4 GB</td>
<td align="center">80 GB</td>
<td align="center">1 G</td>
<td align="center">3 TB / 月</td>
<td align="center">$19.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/46" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">5 核</td>
<td align="center">8 GB</td>
<td align="center">160 GB</td>
<td align="center">1 G</td>
<td align="center">4 TB / 月</td>
<td align="center">$39.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/47" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">6 核</td>
<td align="center">16 GB</td>
<td align="center">320 GB</td>
<td align="center">1 G</td>
<td align="center">5 TB / 月</td>
<td align="center">$79.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/48" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">普通</td>
<td align="center">7 核</td>
<td align="center">24 GB</td>
<td align="center">480 GB</td>
<td align="center">1 G</td>
<td align="center">6 TB / 月</td>
<td align="center">$119.99 / 月</td>
<td align="center"><a href="https://on.affpass.com/go/bwg/49" rel="nofollow">购买</a></td>
</tr>
</tbody>
</table>
<p>选择哪个套餐？如果你不知道选择哪个套餐<br>
下面这是最常见的购买套餐</p>
<table>
<thead>
<tr>
<th align="center">线路</th>
<th align="center">CPU</th>
<th align="center">内存</th>
<th align="center">硬盘</th>
<th align="center">带宽</th>
<th align="center">流量</th>
<th align="center">价格</th>
<th align="center">链接</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">普通</td>
<td align="center">2 核</td>
<td align="center">1024 MB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">1 TB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/44" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2</td>
<td align="center">1 核</td>
<td align="center">1024 MB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/57" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">1 核</td>
<td align="center">512 MB</td>
<td align="center">10 GB</td>
<td align="center">1 G</td>
<td align="center">300GB / 月</td>
<td align="center"><strong>$39.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/71" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">1 核</td>
<td align="center">512 MB</td>
<td align="center">10 GB</td>
<td align="center">1 G</td>
<td align="center">500GB / 月</td>
<td align="center"><strong>$49.99 / 年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/94" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">2 核</td>
<td align="center">1024 MB</td>
<td align="center">20 GB</td>
<td align="center">1 G</td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$25.99 / 季</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/72" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">CN2 GIA</td>
<td align="center">2 核</td>
<td align="center">1 GB</td>
<td align="center">20 GB</td>
<td align="center"><strong>2.5 G</strong></td>
<td align="center">1000GB / 月</td>
<td align="center"><strong>$65.99 / 半年</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/87" rel="nofollow">购买</a></td>
</tr>
<tr>
<td align="center">香港</td>
<td align="center">2 核</td>
<td align="center">2048 MB</td>
<td align="center">40 GB</td>
<td align="center">1 G</td>
<td align="center">500GB / 月</td>
<td align="center"><strong>$89.99 / 月</strong></td>
<td align="center"><a href="https://on.affpass.com/go/bwg/95" rel="nofollow">购买</a></td>
</tr>
</tbody>
</table>
<p>没有找到合适的套餐？你可以前往官网详细查看：<a href="https://on.affpass.com/go/bwg" rel="nofollow">https://bwh88.net/cart.php</a></p>
<p>哪个套餐好？<br>
一般来说，<strong>推荐购买 香港线路</strong> 或 <strong>CN2 GIA 线路</strong>，或者哪个便宜选择那个，说着当然如果你使用量比较多或者想要分享给同学和朋友一起用的话，选择合适的套餐即可。又或者你土豪的话，选择最贵的也行。</p>
<p><strong>VPS 速度：香港线路 &gt; CN2 GIA 线路 &gt; CN2 线路 &gt; 普通线路</strong></p>
<p><strong>香港套餐 VPS 的速度最快。</strong> 如果你非常在乎速度的话，建议购买香港线路的 VPS，当然，但价格贵，流量相对其他套餐来说也是比较少的……退一步的选择是 CN2 GIA 线路，这个线路的速度也比较好。</p>
<p>线路是比较重要的，像香港和 CN2 GIA 线路到晚上一般不会怎么炸，其他的到了晚上可能会出现很慢慢的感觉。</p>
<p>我本人比较推荐 CN2 GIA 线路，稳定性，速度与价格适中选择，当然啦！如果你觉得价格太贵了，推荐你查看一下<a href="https://justmysocks.xyz/buy-justmysocks/" rel="nofollow">
     Just My Socks  
</a>
，搬瓦工官方出品的代理服务，同样是 CN2 GIA 线路，<strong>每月仅需 $2.88 起！</strong>并且支持退款，放心无忧，再也不用自己折腾搭建了，<strong>最最最最重要的是：被墙自动换 IP，无须担心 IP 被墙！</strong><br>
Just My Socks 购买教程在这里：<a href="https://justmysocks.xyz/buy-justmysocks/" rel="nofollow">
     Just My Socks 详细图文购买教程  
</a>
</p>
<p>毫无疑问！绝对的一分钱一分货。</p>
<blockquote>
<p>如果出现 out of stock 这样的提示，那就是这个套餐卖完了，选择其他套餐即可。</p>
</blockquote>
<h2 id="user-content-添加到购物车">
<a id="user-content-添加到购物车" class="anchor" href="#%E6%B7%BB%E5%8A%A0%E5%88%B0%E8%B4%AD%E7%89%A9%E8%BD%A6" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>添加到购物车</h2>
<p>在上面表格中选择想要购买的套餐，然后点击 <code>购买</code> 即可。<br>
将 VPS 添加到购物车</p>
<img src="https://camo.githubusercontent.com/5231c8bef9232101ba25dc88f75030f3b864dc7f/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343734323638322e706e67" alt="Add to Cart" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684742682.png">
<p>说明一下，在Billing Cycle选项那里选择：<code>$xxxx USD Annually</code>，按年付的意思</p>
<p><strong>推荐按年付，比按月付最高可省55%的钱</strong><br>
Location 选择: <code>HK - Hong Kong xxxxx</code> （如果你购买的是香港线路的话）<br>
否则选择: <code>US - Los Angeles xxxxx</code><br>
然后点击<code>Add To Cart</code></p>
<h2 id="user-content-结算">
<a id="user-content-结算" class="anchor" href="#%E7%BB%93%E7%AE%97" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>结算</h2>
<p>推荐使用搬瓦工 6.58% 优惠码：<a href="https://on.affpass.com/go/bwg" rel="nofollow">BWH3HYATVBJW</a></p>
<p>这个优惠码是搬瓦工目前最高优惠的优惠码<br>
输入优惠码之后点击 <code>Validate Code &gt;&gt;</code></p>
<img src="https://camo.githubusercontent.com/ed446f79209aa875414ab823d7eba1c78ab42618/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343734343233632e706e67" alt="输入优惠码" data-canonical-src="https://i.loli.net/2018/11/18/5bf168474423c.png">
<p>然后点击 <code>Checkout</code><br>
如下图所示：已经使用搬瓦工优惠码</p>
<img src="https://camo.githubusercontent.com/b8937e43c26d17f364b2d17ea280325dae1b6e2d/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343730336365632e706e67" alt="Checkout" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684703cec.png">
<p>然后会提示你注册账号 （如果你没账号或者还没登录）<br>
请按照下面图片提示来填写~</p>
<img src="https://camo.githubusercontent.com/078e063cd7051b0eda351904a19735193593dfb7/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313664613638333263362e706e67" alt="Checkout now" data-canonical-src="https://i.loli.net/2018/11/18/5bf16da6832c6.png">
<p>要注意的是，Country 选项记得选择 <code>China</code>，Payment Method 选择 <code>Alipay</code><br>
不要忘了勾上 I have read and agree to the Terms of Service<br>
然后 <code>Complete Order</code></p>
<div>
</div>
<h2 id="user-content-付款">
<a id="user-content-付款" class="anchor" href="#%E4%BB%98%E6%AC%BE" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>付款</h2>
<p>点击 <code>Pay now</code><br>
之后便会跳转到支付宝付款界面，完成付款即可</p>
<img src="https://camo.githubusercontent.com/a918608ce61c5804c317efd53866fda2a14154be/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733323137352e706e67" alt="Pay now" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684732175.png">
<h2 id="user-content-获取vps信息">
<a id="user-content-获取vps信息" class="anchor" href="#%E8%8E%B7%E5%8F%96vps%E4%BF%A1%E6%81%AF" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>获取VPS信息</h2>
<blockquote>
<p>备注：按住 Ctrl + 单击， 即可在新窗口打开链接</p>
</blockquote>
<p>确保你已经成功付款之后<br>
打开：<a href="https://bwh8.net/clientarea.php?action=products" rel="nofollow">https://bwh8.net/clientarea.php?action=products</a><br>
选择 <code>KiwiVM Control Panel</code><br>
如果出现以下界面，稍等一会，等待资源分配即可。</p>
<img src="https://camo.githubusercontent.com/11067b4314f694dfc96fae10222655b8e4ed9c11/68747470733a2f2f692e6c6f6c692e6e65742f323031372f30392f30352f353961653861386663383365322e6a7067" alt="Task in progress" data-canonical-src="https://i.loli.net/2017/09/05/59ae8a8fc83e2.jpg">
<p>等待两三分钟，刷新一下。<br>
这是已经在运行的界面，请记下 <code>IP address</code>然后点击 <code>stop</code></p>
<img src="https://camo.githubusercontent.com/d4ee928e535934f872362bf2ba63ebdc23f66fd2/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733336365632e706e67" alt="停止VPS" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684733cec.png">
<p>当出现：Great Success! Virtual server will stop in a few seconds. 相关提示<br>
证明 VPS 已经停止了，我们需要重装一个系统。点击左边的 <code>Install new OS</code><br>
之后选择 <code>debian-9-x86_64</code><br>
再勾上：I agree that all existing data on my VPS will be lost.<br>
然后点击 <code>Reload</code></p>
<img src="https://camo.githubusercontent.com/3d25c0757da8b8ecaa62812053a04563310b2f47/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31322f356265393034633332663331622e6a7067" alt="Install new OS" data-canonical-src="https://i.loli.net/2018/11/12/5be904c32f31b.jpg">
<p>当点击 <code>Reload</code> 之后，稍等片刻将会出现下图所示的界面，<br>
请务必记下： <code>You will need a new root password to access your VPS：xxxx</code><br>
还有：<code>New SSH Port:</code><br>
一个是root密码，一个是SSH端口</p>
<img src="https://camo.githubusercontent.com/10063395e1bdc138ffc4923acd4c21447d323a9a/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733623333642e706e67" alt="Reload" data-canonical-src="https://i.loli.net/2018/11/18/5bf168473b33d.png">
<p>OK，这时我们已经获取到VPS的信息了。</p>
<h2 id="user-content-安装-xshell">
<a id="user-content-安装-xshell" class="anchor" href="#%E5%AE%89%E8%A3%85-xshell" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>安装 Xshell</h2>
<blockquote>
<p>备注：按住 Ctrl + 单击， 即可在新窗口打开链接</p>
</blockquote>
<p>Xshell 是一个易用的 SSH 客户端，要登录 VPS，当然需要 SSH 客户端</p>
<p><a href="https://fingerit-my.sharepoint.com/:u:/g/personal/ai_fingertc_com/EeP_cDRqGvpMtLoaJc1zk5AB-nDlc71rt9fQWIH4I5ShPg?e=jvAzk6" rel="nofollow">Xshell 下载链接点我</a></p>
<p>这是一个绿色版本的 Xshell ，打开链接后，就点击 <code>下载</code>，下载好了之后，就双击打开，然后点击 <code>浏览...</code> 可以选择解压的路径，比如说 D 盘，之后再选择 <code>解压</code> 即可。</p>
<img src="https://camo.githubusercontent.com/33bd04fff3e18d228d241ca61ee4e3eae7a67e95/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31322f32372f356332346630633939356238342e6a7067" alt="解压 Xshell" data-canonical-src="https://i.loli.net/2018/12/27/5c24f0c995b84.jpg">
<p>然后在解压的目录找到 <code>Xshell+Xftp 绿色版本</code> 文件夹，打开它，之后找到 <code>!安装.bat</code> 并且右键选择 <code>以管理员身份运行</code>，安装完成后会有一个提示窗口，关闭即可。这样来就安装好了 Xshell</p>
<img src="https://camo.githubusercontent.com/081b50c3fbfa3eaa1f922e8dc2fcd6d61091fdc6/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31322f32372f356332346630633939393461342e6a7067" alt="安装 Xshell" data-canonical-src="https://i.loli.net/2018/12/27/5c24f0c9994a4.jpg">
<h2 id="user-content-登录vps">
<a id="user-content-登录vps" class="anchor" href="#%E7%99%BB%E5%BD%95vps" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>登录VPS</h2>
<p>在桌面找到 Xshell ，打开它，新建一个会话。</p>
<img src="https://camo.githubusercontent.com/5dd92682b8378fda907a8b0e749464c7f195e408/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31322f32372f356332346630633864373866362e6a7067" alt="新建会话" data-canonical-src="https://i.loli.net/2018/12/27/5c24f0c8d78f6.jpg">
<p>主机写上你的 VPS IP 地址，端口写上 SSH 端口。</p>
<img src="https://camo.githubusercontent.com/84ac266197ef8856cab707c79d69276d7a18bac0/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733353737362e706e67" alt="new" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684735776.png">
<p>之后点击 用户身份验证，用户名：<code>root</code>，密码：你的 root 密码。然后点击确定</p>
<img src="https://camo.githubusercontent.com/3314a41d15c2b9c177fcdbe7d3a2aca59875908c/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733376633632e706e67" alt="user-and-passwd" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684737f3c.png">
<p>之后选择连接。</p>
<img src="https://camo.githubusercontent.com/b77bb2449919d8ba8ba2377012692ee5764423a9/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313638343733396161622e706e67" alt="连接" data-canonical-src="https://i.loli.net/2018/11/18/5bf1684739aab.png">
<p>然后会提示SSH安全警告，选择，接受并保存。</p>
<img src="https://camo.githubusercontent.com/f02cefd58b2dba6607080a356d4e3c0677a4434d/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313566346230346337322e706e67" alt="SSH 安全警告" data-canonical-src="https://i.loli.net/2018/11/18/5bf15f4b04c72.png">
<p>这是登录成功后的界面</p>
<img src="https://camo.githubusercontent.com/a20002103ba9858a905de077c130b23a0a28b59c/68747470733a2f2f692e6c6f6c692e6e65742f323031382f31312f31382f356266313566346230636433332e706e67" alt="登陆成功" data-canonical-src="https://i.loli.net/2018/11/18/5bf15f4b0cd33.png">
<h2 id="user-content-安装-v2ray">
<a id="user-content-安装-v2ray" class="anchor" href="#%E5%AE%89%E8%A3%85-v2ray" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>安装 V2Ray</h2>
<p>输入下面命令回车，你可以复制过去，然后在 Xshell 界面按 Shift + Insert 即可粘贴，不能按 Ctrl + V 的。。</p>
<pre><code>bash &lt;(curl -s -L https://git.io/v2ray.sh)
</code></pre>
<div>
</div>
<blockquote>
<p>如果提示 curl: command not found ，那是因为你的 VPS 没装 Curl<br>
ubuntu/debian 系统安装 Curl 方法: <code>apt-get update -y &amp;&amp; apt-get install curl -y</code><br>
centos 系统安装 Curl 方法: <code>yum update -y &amp;&amp; yum install curl -y</code><br>
安装好 curl 之后就能安装脚本了</p>
</blockquote>
<p>然后选择安装，即是输入 1 回车<br>
选择传输协议，如果没有特别的需求，使用默认的 TCP 传输协议即可，直接回车<br>
选择端口，如果没有特别的需求，使用默认的端口即可，直接回车<br>
是否屏蔽广告，除非你真的需要，一般来说，直接回车即可</p>
<img src="https://camo.githubusercontent.com/734eac925355bc405fcc603dc6d44956153061b6/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323463666530352e6a7067" alt="安装 V2Ray" data-canonical-src="https://i.loli.net/2019/01/05/5c305224cfe05.jpg">
<p>是否配置 Shadowsocks ，如果不需要就直接回车，否则就输入 Y 回车<br>
Shadowsocks 端口，密码，加密方式这些东西自己看情况配置即可，我个人当然是全部直接回车。。<br>
OK，按回车继续</p>
<img src="https://camo.githubusercontent.com/eec1b155bc310b7aaa33ae727a011a2a8625bf00/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323461643131632e6a7067" alt="配置 Shadowsocks" data-canonical-src="https://i.loli.net/2019/01/05/5c305224ad11c.jpg">
<p>安装信息，如果确保没有什么问题了，按回车继续</p>
<img src="https://camo.githubusercontent.com/3b7eddf949a9d8aec9a04ae19a7bd49991817085/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323438636133652e6a7067" alt="安装信息" data-canonical-src="https://i.loli.net/2019/01/05/5c3052248ca3e.jpg">
<p>(备注，安装信息会因你的配置而变化..不用在乎这截图)<br>
(备注，由于我懒…脚本显示的一些信息可能会跟上面的截图有少许不同，但实际上都是很简单明了的)</p>
<h2 id="user-content-v2ray-安装完成">
<a id="user-content-v2ray-安装完成" class="anchor" href="#v2ray-%E5%AE%89%E8%A3%85%E5%AE%8C%E6%88%90" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>V2Ray 安装完成</h2>
<p>OK，此时 V2Ray 已经安装完成了。</p>
<img src="https://camo.githubusercontent.com/85637928f4e109419ff40c8c219adf6684424a4b/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323462626437352e6a7067" alt="V2Ray 安装完成" data-canonical-src="https://i.loli.net/2019/01/05/5c305224bbd75.jpg">
<p>如上图所示，V2Ray 配置信息，Shadowsocks 配置信息都有了<br>
如果你使用过 Shadowsocks ，那么现在你可以测试一下 Shadowsocks 配置了，看看是否能正常使用。<br>
如果你使用过 V2Ray 某些客户端，那么现在也可以测试一下配置了。<br>
(备注，可能某些 V2Ray 客户端的选项或描述略有不同，但事实上，上面的 V2Ray 配置信息已经足够详细，由于客户端的不同，请对号入座。)</p>
<h2 id="user-content-v2ray-客户端使用教程">
<a id="user-content-v2ray-客户端使用教程" class="anchor" href="#v2ray-%E5%AE%A2%E6%88%B7%E7%AB%AF%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>V2Ray 客户端使用教程</h2>
<p>暂停一下，我想，看这篇的孩子多数都是萌新，由于 V2Ray 已经安装完成了，所以此时你应该尝试使用 V2Ray 来连接上真正的互联网了。</p>
<blockquote>
<p>Windows<br>
<a href="https://github.com/233boy/v2ray/wiki/V2RayN%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">V2RayN使用教程</a></p>
</blockquote>
<h2 id="user-content-v2ray-管理面板">
<a id="user-content-v2ray-管理面板" class="anchor" href="#v2ray-%E7%AE%A1%E7%90%86%E9%9D%A2%E6%9D%BF" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>V2Ray 管理面板</h2>
<p>现在可以尝试一下输入 <code>v2ray</code> 回车，即可管理 V2Ray</p>
<img src="https://camo.githubusercontent.com/f440719cf368dc6b6586a93afc90a4c45bede3dc/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323463363036652e6a7067" alt="V2Ray 管理面板" data-canonical-src="https://i.loli.net/2019/01/05/5c305224c606e.jpg">
<h2 id="user-content-tcp-阻断">
<a id="user-content-tcp-阻断" class="anchor" href="#tcp-%E9%98%BB%E6%96%AD" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>TCP 阻断</h2>
<p>如果你觉得你的小鸡出现了这种情况，那么可以尝试使用 UDP 协议相关的 mKCP<br>
当然，用了我的脚本那是很简单的啦，直接输入 <code>v2ray config</code> 然后选择修改 V2Ray 传输协议<br>
之后再选择 mKCP 相关的就行咯<br>
备注：使用 mKCP 或许还可以提高速度，但由于 UDP 的原因也许会被运营商 Qos，这是无解的。</p>
<h2 id="user-content-快速管理-v2ray">
<a id="user-content-快速管理-v2ray" class="anchor" href="#%E5%BF%AB%E9%80%9F%E7%AE%A1%E7%90%86-v2ray" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>快速管理 V2Ray</h2>
<p><code>v2ray info</code> 查看 V2Ray 配置信息<br>
 <code>v2ray config</code> 修改 V2Ray 配置<br>
 <code>v2ray link</code> 生成 V2Ray 配置文件链接<br>
 <code>v2ray infolink</code> 生成 V2Ray 配置信息链接<br>
 <code>v2ray qr</code> 生成 V2Ray 配置二维码链接<br>
 <code>v2ray ss</code> 修改 Shadowsocks 配置<br>
 <code>v2ray ssinfo</code> 查看 Shadowsocks 配置信息<br>
 <code>v2ray ssqr</code> 生成 Shadowsocks 配置二维码链接<br>
 <code>v2ray status</code> 查看 V2Ray 运行状态<br>
 <code>v2ray start</code> 启动 V2Ray<br>
 <code>v2ray stop</code> 停止 V2Ray<br>
 <code>v2ray restart</code> 重启 V2Ray<br>
 <code>v2ray log</code> 查看 V2Ray 运行日志<br>
 <code>v2ray update</code> 更新 V2Ray<br>
 <code>v2ray update.sh</code> 更新 V2Ray 管理脚本<br>
 <code>v2ray uninstall</code> 卸载 V2Ray</p>
<div>
</div>
<h2 id="user-content-优化-v2ray">
<a id="user-content-优化-v2ray" class="anchor" href="#%E4%BC%98%E5%8C%96-v2ray" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>优化 V2Ray</h2>
<p>由于本人的脚本在 Debian9 系统会自动开启 BBR 优化加速了，所以不需要再安装 BBR 优化了，<br>
如果你还是觉得网络比较慢的话，你可以尝试使用含有 mKCP 的传输协议，这个 mKCP 的东东，简单一点说就像 Kcptun 一样加速，并且还能进行伪装 (可选)，但是由于 mKCP 是使用 UDP 协议的，也许运营商会限速得更加厉害，网络变得更加慢。但不管怎么样，你都可以随时尝试一下。<br>
服务器输入 <code>v2ray config</code> 回车，然后选择 修改 V2Ray 传输协议，再接着选择 mKCP 相关的传输协议即可<br>
如果你是使用其他商家的 VPS 并且是按照此教程流程来安装 V2Ray 的话，那么你可以输入 <code>v2ray bbr</code> 回车，然后选择安装 BBR 或者 锐速 来优化 V2Ray<br>
只是还想再啰嗦一下，如果你是使用国际大厂的 VPS，并且是按照此教程流程来安装 V2Ray 的话，请自行在安全组 (防火墙) 开放端口和 UDP 协议 (如果你要使用含有 mKCP 的传输协议)</p>
<h2 id="user-content-websocket-tls">
<a id="user-content-websocket--tls" class="anchor" href="#websocket--tls" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>WebSocket + TLS</h2>
<p>实现 WebSocket + TLS 超级无敌简单，前提是要拥有一个能正常解析的域名 (并且知道怎么解析域名)<br>
服务器输入 <code>v2ray config</code> 回车，然后选择 修改 V2Ray 传输协议，再选择 WebSocket + TLS，即是输入 4，接着输入你的域名，然后我都懒得说了，脚本都那么简单明了，我还瞎BB干嘛…<br>
哈哈…可能有不少人在折腾 V2Ray 实现 WS + TLS 的时候真的是搞到很蛋痛咯，有些人的教程可能说得不是很清楚，或者是直接忽略小白萌新这些亲爱的用户，嗯，小白们好好加油吧，请尽量多学一些基础知识，别总是做伸手党，对于毫无交集的陌生人，人家并没有任何义务要帮你的啊<br>
偷偷跟你说…使用 WebSocket + TLS 会有断流的问题<br>
多说一句，不要被某些人带节奏，WS + TLS 并不是 V2Ray 的神级配置，该墙还是会墙，墙你不需要理由<br>
备注一下啦，这里我没写怎么教你注册域名啦，怎么解析域名啦，如果你真的想要使用 WebSocket + TLS，那就 自己谷歌摸索一下，其实好简单的啦！<br>
我本人并没有在使用 WS + TLS (WebSocket + TLS)，我用 TCP，就是用一键脚本全程回车的那种懒人</p>
<h2 id="user-content-http-2">
<a id="user-content-http2" class="anchor" href="#http2" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>HTTP/2</h2>
<p>实现 HTTP/2 (h2) 也超级无敌简单，和 WebSocket + TLS 一样，也就是只要一个域名就够<br>
服务器输入 <code>v2ray config</code> 回车，然后选择 修改 V2Ray 传输协议，再选择 HTTP/2，即是输入 16，然后………看上面的 WebSocket + TLS 的相关。<br>
备注一下，HTTP/2 相比 WS + TLS (WebSocket + TLS) ，在浏览网页时有一些优势。速度是差不多的啦</p>
<h2 id="user-content-mkcp">
<a id="user-content-mkcp" class="anchor" href="#mkcp" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>mKCP</h2>
<p>mKCP 这个东东其实就是 KCP 协议，反正你知道是能提速的就行，但是不保证都能提速，还能避免 TCP 阻断，但是也可以会被运营商 Qos.<br>
使用方法：服务器输入 <code>v2ray config</code> 回车，然后选择 修改 V2Ray 传输协议，之后再选择 mKCP 相关的就行</p>
<h2 id="user-content-搬瓦工-vps-速度慢">
<a id="user-content-搬瓦工-vps-速度慢" class="anchor" href="#%E6%90%AC%E7%93%A6%E5%B7%A5-vps-%E9%80%9F%E5%BA%A6%E6%85%A2" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>搬瓦工 VPS 速度慢</h2>
<p>由于本教程使用了 搬瓦工 VPS 做为教程的一部分，那么相信有些新接触 VPS 的同学可能会是按照教程使用了 搬瓦工 VPS 翻墙。<br>
如果你觉得搬瓦工 VPS 速度慢，你可以尝试修改一下端口，服务器输入 <code>v2ray config</code> ，，然后选择 修改 V2Ray 端口 即可，建议使用常见的端口，比如说 443，当然，为了更加安全隐蔽，你可以直接尝试使用 WebSocket + TLS 或者 HTTP/2 协议，但是使用这两个协议对于没有接触过 域名 的同学相对来说会是比较困难的。<br>
搬瓦工 VPS 速度慢的一个主要原因可能会是因为端口限速，如果你已经修改端口为 443，速度还是慢的话，我建议你尝试使用 mKCP 协议。</p>
<h2 id="user-content-telegram-专用代理">
<a id="user-content-telegram-专用代理" class="anchor" href="#telegram-%E4%B8%93%E7%94%A8%E4%BB%A3%E7%90%86" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Telegram 专用代理</h2>
<p>如果你在使用 Telegram 的话，你可以配置一个 Telegram 的专用代理，这样来，在某些情况下你就不需要再开一个代理软件了。<br>
输入 <code>v2ray tg</code> 即可配置 TG 专用代理<br>
配置 Telegram MTProto</p>
<img src="https://camo.githubusercontent.com/76790417fd184b9156d04f34d0020cf42e950ec9/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323438656137342e6a7067" alt="配置Telegram MTProto" data-canonical-src="https://i.loli.net/2019/01/05/5c3052248ea74.jpg">
<p>Telegram MTProto 配置信息</p>
<img src="https://camo.githubusercontent.com/f95d1c5bbe481b175defd9768972498250c7bef4/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323438613130662e6a7067" alt="Telegram MTProto 配置信息" data-canonical-src="https://i.loli.net/2019/01/05/5c3052248a10f.jpg">
<h2 id="user-content-v2ray-多用户">
<a id="user-content-v2ray-多用户" class="anchor" href="#v2ray-%E5%A4%9A%E7%94%A8%E6%88%B7" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>V2Ray 多用户</h2>
<p>目前此 V2Ray 一键脚本只支持配置一个 V2Ray 账号…一个 Shadowsocks 账号<br>
说着当然，如果你是大佬，配置 多用户 这种事，不是分分钟的事么？</p>
<h2 id="user-content-查看配置-修改配置-端口-传输协议">
<a id="user-content-查看配置--修改配置--端口--传输协议-" class="anchor" href="#%E6%9F%A5%E7%9C%8B%E9%85%8D%E7%BD%AE--%E4%BF%AE%E6%94%B9%E9%85%8D%E7%BD%AE--%E7%AB%AF%E5%8F%A3--%E4%BC%A0%E8%BE%93%E5%8D%8F%E8%AE%AE-" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>查看配置 / 修改配置 / 端口 / 传输协议…… ？</h2>
<p>请看上面的快速管理。。。或者直接输入 <code>v2ray</code> 回车，找到你想要执行的功能。</p>
<h2 id="user-content-哪个传输协议好">
<a id="user-content-哪个传输协议好" class="anchor" href="#%E5%93%AA%E4%B8%AA%E4%BC%A0%E8%BE%93%E5%8D%8F%E8%AE%AE%E5%A5%BD" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>哪个传输协议好？</h2>
<p>心中无杂念，用 TCP<br>
ISP 常作怪，用 动态端口<br>
小鸡速度不好，用 mKCP<br>
处子之身，用 WS + TLS</p>
<h2 id="user-content-v2ray-脚本说明">
<a id="user-content-v2ray-脚本说明" class="anchor" href="#v2ray-%E8%84%9A%E6%9C%AC%E8%AF%B4%E6%98%8E" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>V2Ray 脚本说明</h2>
<p><a href="https://github.com/233boy/v2ray/wiki/V2Ray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC">V2Ray 一键安装脚本</a></p>
<h2 id="user-content-反馈问题">
<a id="user-content-反馈问题" class="anchor" href="#%E5%8F%8D%E9%A6%88%E9%97%AE%E9%A2%98" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>反馈问题</h2>
<p>请先查阅：<a href="https://233v2.com/post/10/" rel="nofollow">V2Ray 一键安装脚本疑问集合</a><br>
Telegram 群组：<a href="https://t.me/blog233" rel="nofollow">
     https://t.me/blog233 
</a>
<br>
Github 反馈：<a href="https://github.com/233boy/v2ray/issues">
     https://github.com/233boy/v2ray/issues 
</a>
<br>
任何有关于 V2Ray 的问题，请自行到 V2Ray 官方反馈。<br>
<strong>目前只支持配置一个 V2Ray 账号…一个 Shadowsocks 账号。。不支持 SSR。。</strong></p>
<h2 id="user-content-分享">
<a id="user-content-分享" class="anchor" href="#%E5%88%86%E4%BA%AB" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>分享</h2>
<p>如果这篇文章对你帮助的话，记得分享给你的小伙伴们。</p>
<h2 id="user-content-其他">
<a id="user-content-其他" class="anchor" href="#%E5%85%B6%E4%BB%96" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>其他</h2>
<p>请勿违反国家法律法规，否则后果自负！<br>
低调低调低调。</p>
<h2 id="user-content-资助-v2ray">
<a id="user-content-资助-v2ray" class="anchor" href="#%E8%B5%84%E5%8A%A9-v2ray" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>资助 V2Ray</h2>
<p>如果你觉得 V2Ray 很好用，能解决你的某些问题，请考虑 <a href="https://www.v2ray.com/chapter_00/02_donate.html" rel="nofollow">
     资助 V2Ray 发展  
</a>
。</p>
<h2 id="user-content-结束">
<a id="user-content-结束" class="anchor" href="#%E7%BB%93%E6%9D%9F" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>结束</h2>
<p>我有写少了什么吗？我这种小小白萌新看了这教程都觉得很明白了啊。<br>
一次不会，那么就两次，还是不会，那就再来一次。可还是不会啊？大佬请收下我的膝盖。</p>