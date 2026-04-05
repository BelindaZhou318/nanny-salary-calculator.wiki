Welcome to the nanny-salary-calculator wiki!
<h2>一、产品概述</h2>
<p>该产品帮助雇主自动结算育儿嫂工资，减少人工计算成本，并保障工资透明与准确性。</p>
<p>核心特点：</p>
<ul>
<li>无需登录，直接访问 H5 页面</li>
<li>自动计算工作天数和工资</li>
<li>节假日工资只计<strong>法定节假日当天</strong>（不含周末调休）</li>
<li>日期选择器支持手动选择 + 快捷选项（当月当前/当月全部）</li>
<li>支持导出工资条 PDF/Excel</li>
<li>显示文案：今天是你陪伴宝宝的第 X 天，每天自动更新</li>
<li>金额精确到元，四舍五入</li>
</ul>
<hr>
<h2>二、核心功能</h2>
<h3>1. 育儿嫂信息管理</h3>

字段 | 类型 | 描述
-- | -- | --
姓名 | 文本 | 育儿嫂姓名
联系方式 | 文本 | 手机号
日薪 | 数字 | 日薪（元）
月薪 | 数字 | 月薪（元）
服务周期 | 日期 | 起始-结束日期
节假日 | 日期列表 | 法定节假日（只计算当天，不含周末调休）


<blockquote>
<p>注：节假日工资只计算<strong>法定节假日当天</strong>，不计算周末调休或调休补班日</p>
</blockquote>
<hr>
<h2>七、技术实现建议</h2>
<ol>
<li><strong>前端</strong>：Vibe Coding生成 H5 页面</li>
<li><strong>数据库</strong>：Vibe Coding 云数据库 或 Airtable</li>
<li><strong>工资计算</strong>：公式字段绑定自动计算</li>
<li><strong>导出 PDF/Excel</strong>：Vibe Coding 内置组件</li>
<li><strong>页面访问</strong>：无需登录，直接扫码访问</li>
</ol>
<!-- notionvc: 6c38803c-e115-4eef-9d70-2651419ffed2 -->