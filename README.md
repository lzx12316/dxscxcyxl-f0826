# 大学生创新创业训练项目管理系统设计与实现

> 🎓 **计算机毕业设计 · 大学生创新创业训练项目管理系统设计与实现**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/14.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>大学生创新创业训练项目管理系统设计与实现</h1>
<h2>项目概述</h2>
<p>本项目旨在构建一个高效、规范的大学生创新创业训练项目全生命周期管理平台。系统核心功能涵盖项目申报、立项指派、多阶段答辩管理（初期、中期、结题）及最终评价，同时整合学生、教师与专家用户管理及公告发布功能。适用人群包括高校教务管理人员、参与双创项目的师生及评审专家。技术架构采用前后端分离模式，后端基于 Spring Boot 框架，集成 MyBatis-Plus 进行数据持久化操作，并使用 Apache Shiro 实现安全权限控制，前端通过 Vue 技术栈构建管理界面，确保系统具备良好的可维护性与扩展性。</p>
<h2>技术架构</h2>
<h3>1. 总体架构设计</h3>
<p>本项目采用典型的 B/S 架构，遵循前后端分离的开发模式。虽然项目类型为 <code>vue-integrated</code>，但根据路由配置仅存在后台管理路径且无前台导航菜单，表明系统主要面向管理员及内部角色提供统一的管理入口。</p>
<ul>
<li><strong>后端层</strong>：基于 Java 语言开发，使用 Spring Boot 作为基础框架，利用其自动配置特性快速搭建 Web 服务。数据访问层采用 MyBatis-Plus，简化了 SQL 映射文件的编写，提高了 CRUD 操作的效率。</li>
<li><strong>安全层</strong>：集成 Apache Shiro 框架，负责用户身份认证（Authentication）和授权（Authorization），确保只有具备相应权限的角色才能访问特定的业务模块。</li>
<li><strong>前端层</strong>：基于 Vue.js 框架构建单页应用（SPA），通过 Axios 等工具与后端 RESTful API 进行交互，实现数据的动态渲染和用户操作反馈。</li>
</ul>
<h3>2. 核心技术选型理由</h3>
<ul>
<li><strong>Spring Boot</strong>：提供了丰富的起步依赖和自动配置能力，降低了项目搭建复杂度，适合快速开发中小型管理系统。</li>
<li><strong>MyBatis-Plus</strong>：在 MyBatis 基础上增强了通用 CRUD 功能和条件构造器，减少了样板代码，提升了开发速度。</li>
<li><strong>Shiro</strong>：相比 Spring Security，Shiro 更轻量级，API 简洁直观，非常适合本项目中基于角色（RBAC）的权限控制需求。</li>
<li><strong>MySQL</strong>：作为关系型数据库，支持事务处理和高并发读取，满足项目数据存储的结构化和一致性要求。</li>
</ul>
<h3>3. 数据库设计要点</h3>
<p>数据库设计围绕“人”、“事”、“物”三大维度展开：</p>
<ul>
<li><strong>用户实体</strong>：包含 <code>Users</code>（管理员/通用用户）、<code>Xuesheng</code>（学生信息）、<code>Jiaoshi</code>（教师信息）、<code>Zhuanjia</code>（专家信息）。需建立用户与角色的关联表以支持权限分配。</li>
<li><strong>项目实体</strong>：包含 <code>Xiangmuleibie</code>（项目类别字典）、<code>Xiangmuzhipai</code>（项目指派记录）、<code>Xiangmushenqing</code>（项目申请详情）。</li>
<li><strong>流程实体</strong>：包含 <code>Chuqidabian</code>（初期答辩）、<code>Zhongqidabian</code>（中期答辩）、<code>Jietidabian</code>（结题答辩）、<code>Jietipingjia</code>（结题评价）。这些表通常包含外键关联至项目申请表，并记录答辩时间、结果及评语。</li>
<li><strong>公共实体</strong>：包含 <code>Gonggaoxinxi</code>（公告信息）、<code>Config</code>（系统配置）、<code>File</code>（文件存储元数据）。</li>
</ul>
<h2>功能模块</h2>
<p>由于项目未设置独立的前台用户门户，所有功能均通过后台管理系统入口进行访问和操作。以下模块均位于后台路由中，供不同权限的用户使用。</p>
<h3>1. 系统基础管理模块</h3>
<ul>
<li><strong>用户登录 (<code>/login</code>)</strong>：提供统一的身份认证入口，验证用户名和密码，加载对应角色的权限菜单。</li>
<li><strong>首页概览 (<code>/index</code>)</strong>：展示系统关键数据统计或快捷操作入口，帮助管理员快速掌握系统运行状态。</li>
</ul>
<h3>2. 人员信息管理模块</h3>
<ul>
<li><strong>学生管理 (<code>/xuesheng</code>)</strong>：支持对学生基本信息的增删改查，包括学号、姓名、专业、联系方式等，用于关联后续的项目申报资格。</li>
<li><strong>教师管理 (<code>/jiaoshi</code>)</strong>：维护指导教师信息，包括工号、职称、所属院系等，以便在项目指派时选择对应的指导老师。</li>
<li><strong>专家管理 (<code>/zhuanjia</code>)</strong>：录入评审专家资料，包括研究领域、联系方式等，为答辩环节提供评委人选池。</li>
</ul>
<h3>3. 项目全流程管理模块</h3>
<ul>
<li><strong>项目类别管理 (<code>/xiangmuleibie</code>)</strong>：定义和管理创新创业项目的分类体系（如互联网+、科研创新等），为项目申报提供标准化选项。</li>
<li><strong>项目申请管理 (<code>/xiangmushenqing</code>)</strong>：审核学生提交的项目申请书，查看申报详情、团队成员及计划内容，执行通过或驳回操作。</li>
<li><strong>项目指派管理 (<code>/xiangmuzhipai</code>)</strong>：将已立项的项目分配给指定的指导教师团队，建立项目与指导关系的绑定。</li>
</ul>
<h3>4. 答辩与评价管理模块</h3>
<ul>
<li><strong>初期答辩管理 (<code>/chuqidabian</code>)</strong>：记录项目启动阶段的答辩安排、参与专家、答辩时间及初步意见。</li>
<li><strong>中期答辩管理 (<code>/zhongqidabian</code>)</strong>：跟踪项目实施过程中的阶段性检查，录入中期汇报情况及专家评审结果。</li>
<li><strong>结题答辩管理 (<code>/jietidabian</code>)</strong>：管理项目结束时的最终答辩流程，包括答辩组组建、现场评分记录等。</li>
<li><strong>结题评价管理 (<code>/jietipingjia</code>)</strong>：汇总结题后的综合评价指标，生成最终的项目验收结论和等级评定。</li>
</ul>
<h3>5. 信息发布与辅助模块</h3>
<ul>
<li><strong>公告信息管理 (<code>/gonggaoxinxi</code>)</strong>：发布关于项目申报截止、答辩安排、政策变动等重要通知，确保信息传达的及时性。</li>
</ul>
<h2>用户角色与权限</h2>
<p>系统基于 Apache Shiro 实现细粒度的权限控制，主要涉及以下角色及其职能范围：</p>
<table>
<thead>
<tr>
<th align="left">角色名称</th>
<th align="left">描述</th>
<th align="left">主要权限范围</th>
</tr>
</thead>
<tbody><tr>
<td align="left"><strong>超级管理员 (Admin)</strong></td>
<td align="left">系统的最高权限拥有者，负责整体运维。</td>
<td align="left">- <strong>全部模块访问权</strong>：可查看所有后台路由页面。- <strong>用户管理</strong>：创建、编辑、删除学生、教师、专家账号。- <strong>配置管理</strong>：修改系统参数、上传配置文件。- <strong>数据审计</strong>：监控项目全流程状态，干预异常数据。</td>
</tr>
<tr>
<td align="left"><strong>教务处/项目负责人</strong></td>
<td align="left">负责项目具体业务流程管理的操作人员。</td>
<td align="left">- <strong>项目管理</strong>：审核项目申请、执行项目指派。- <strong>答辩组织</strong>：安排初期、中期、结题答辩的时间与人员。- <strong>公告发布</strong>：撰写并发布系统公告。- <em>注：此角色权限通常由 Admin 分配，若源码未显式区分子角色，则上述操作均由 Admin 完成。</em></td>
</tr>
<tr>
<td align="left"><strong>普通用户 (隐含)</strong></td>
<td align="left">在本系统中，学生、教师、专家的数据主要作为被管理对象存在于数据库中。</td>
<td align="left">- <strong>只读或受限访问</strong>：若无独立前台，他们可能不直接登录后台，而是通过管理员代为录入或查询。若有特定视图权限，仅可查看与自己相关的项目进度或公告。</td>
</tr>
</tbody></table>
<p><em>说明：根据提供的 Controller 列表和路由，目前明确可见的操作主体为 <code>admin</code>。系统中的 <code>XueshengController</code>, <code>JiaoshiController</code> 等主要是对这类人群数据进行 CRUD 操作的管理接口，而非独立的自助服务门户。</em></p>
<h2>项目特色与创新点</h2>
<ol>
<li><p><strong>全生命周期闭环管理</strong>：
   区别于传统仅关注“申报”的系统，本项目覆盖了从“类别定义 -&gt; 申请 -&gt; 指派 -&gt; 初期答辩 -&gt; 中期答辩 -&gt; 结题答辩 -&gt; 结题评价”的完整链条。这种设计符合大学生创新创业训练计划（大创）的实际管理规范，确保了项目过程的可追溯性和完整性。</p>
</li>
<li><p><strong>多角色协同的数据隔离与关联</strong>：
   系统设计了独立的学生、教师、专家实体表，并通过 <code>Xiangmuzhipai</code>（项目指派）和各类 <code>Dabian</code>（答辩）表建立复杂的关联关系。这不仅实现了数据的规范化存储，还为后续的统计分析（如某位教师的指导工作量、某专家的评审通过率）奠定了数据基础。</p>
</li>
<li><p><strong>标准化的流程节点控制</strong>：
   将答辩环节细分为“初期”、“中期”、“结题”三个独立的路由模块（<code>/chuqidabian</code>, <code>/zhongqidabian</code>, <code>/jietidabian</code>），强制引导用户按照标准时间节点进行操作，避免了流程混乱，提升了管理效率。</p>
</li>
<li><p><strong>轻量级安全架构</strong>：
   选用 Shiro 而非重型的安全框架，结合 MyBatis-Plus 的代码生成优势，在保证系统安全性（认证与授权）的同时，极大地降低了开发和维护成本，适合高校内部中小型管理系统的快速迭代与部署。</p>
</li>
</ol>
<h2>部署环境</h2>
<p>为了确保系统的稳定运行，建议采用以下软硬件环境进行部署：</p>
<h3>1. 硬件环境</h3>
<ul>
<li><strong>服务器</strong>：CPU 2核及以上，内存 4GB 及以上，硬盘空间 50GB 以上（预留日志和数据增长空间）。</li>
<li><strong>网络</strong>：稳定的局域网或互联网连接，开放默认端口（通常为 8080 或自定义端口）。</li>
</ul>
<h3>2. 软件环境</h3>
<ul>
<li><strong>操作系统</strong>：Windows Server / Linux (CentOS 7+, Ubuntu 18.04+)</li>
<li><strong>Java 运行环境</strong>：JDK 1.8 或 JDK 11（推荐 JDK 1.8，兼容性好）</li>
<li><strong>数据库</strong>：MySQL 5.7 或 MySQL 8.0</li>
<li><em>注意</em>：需确保字符集设置为 <code>utf8mb4</code> 以支持特殊符号和多语言。</li>
<li><strong>Web 容器</strong>：内置 Tomcat（由 Spring Boot Starter Web 提供）</li>
<li><strong>Node.js</strong>：版本 14.x 或 16.x（用于前端 Vue 项目的编译打包，若为集成部署，生产环境只需静态资源即可，无需 Node 运行时，但开发环境必备）</li>
<li><strong>Maven</strong>：版本 3.6+（用于后端项目依赖管理和构建）</li>
</ul>
<h3>3. 部署步骤简述</h3>
<ol>
<li><strong>数据库初始化</strong>：安装 MySQL，创建数据库实例，导入项目所需的 SQL 脚本（建表语句及初始数据）。</li>
<li><strong>后端配置</strong>：修改 <code>application.yml</code> 或 <code>application.properties</code> 中的数据库连接 URL、用户名、密码以及服务器端口。</li>
<li><strong>前端构建</strong>：进入前端项目目录，执行 <code>npm install</code> 安装依赖，然后执行 <code>npm run build</code> 生成静态文件。</li>
<li><strong>集成部署</strong>：将生成的前端静态文件放入后端项目的 <code>static</code> 或 <code>templates</code> 目录下，或者配置 Nginx 反向代理分别指向后端服务和前端静态资源。</li>
<li><strong>启动服务</strong>：运行后端 JAR 包 (<code>java -jar xxx.jar</code>)，访问浏览器输入地址即可进入登录页面。</li>
</ol>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
<li>集成 Shiro 权限框架实现角色权限控制</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>后台管理端</h3>
<h4>后台-初期答辩</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="后台-初期答辩"></a></p>
<h4>后台-公告信息</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="后台-公告信息"></a></p>
<h4>后台首页</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="后台首页"></a></p>
<h4>后台-教师</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="后台-教师"></a></p>
<h4>后台-结题答辩</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="后台-结题答辩"></a></p>
<h4>后台-结题评价</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="后台-结题评价"></a></p>
<h4>后台-登录</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="后台-登录"></a></p>
<h4>后台-项目类别</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="后台-项目类别"></a></p>
<h4>后台-项目申请</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="后台-项目申请"></a></p>
<h4>后台-项目指派</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="后台-项目指派"></a></p>
<h4>后台-学生</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/11.jpg" alt="后台-学生"></a></p>
<h4>后台-中期答辩</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/12.jpg" alt="后台-中期答辩"></a></p>
<h4>后台-专家</h4>
<p><a href="https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github" title="查看完整源码"><img src="images/13.jpg" alt="后台-专家"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 大学生创新创业训练项目管理系统设计与实现 |
| 运行截图 | 本文 13 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github](https://geekcode.top/archives/%E5%A4%A7%E5%AD%A6%E7%94%9F%E5%88%9B%E6%96%B0%E5%88%9B%E4%B8%9A%E8%AE%AD%E7%BB%83%E9%A1%B9%E7%9B%AE%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
