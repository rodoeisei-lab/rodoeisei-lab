---
title: 個人ばく露測定を基礎から学ぶ
description: 個人ばく露測定について、測定目的、対象者の選定、呼吸域でのサンプリング、測定時間、結果の評価、作業環境測定との関係、2026年10月改正を整理します。
eyebrow: 個人ばく露測定
lead: 作業者がどの程度化学物質にばく露しているかを把握し、対策につなげるための考え方を基礎から確認します。
permalink: /personal-exposure-measurement/
---

<div class="topic-hub topic-hub--exposure chemical-hub">
<section class="topic-hub__intro chemical-intro" aria-labelledby="exposure-about">
<p class="topic-hub__label chemical-section-label">基礎</p>
<h2 id="exposure-about">個人ばく露測定とは</h2>
<p>代表的には、作業者の身体に試料採取機器を装着し、顔の近くの<strong>呼吸域の空気中にある有害物質濃度</strong>を把握する測定です。作業者の移動や作業内容の変化を含めて確認できますが、体内へ実際に吸収された量や健康影響を直接測る検査ではありません。</p>
<p>2026年10月1日から、個人ばく露測定は作業環境測定法に定義されています。C・D測定との使い分けは、測定目的、採取の計画、結果の評価方法を確認すると分かります。</p>
<p><a href="{{ '/tools/measurement-method-selector/' | relative_url }}"><strong>測定方法の選択ナビ</strong></a>を使うと、A・B測定、C・D測定、個人ばく露測定、確認測定、第3管理区分の測定を目的から整理できます。</p>
</section>

<section class="topic-hub__section chemical-section" aria-labelledby="exposure-differences">
<div class="topic-hub__heading chemical-section-heading"><p class="topic-hub__label chemical-section-label">目的を混同しない</p><h2 id="exposure-differences">最初に区別したい測定</h2></div>
<dl class="chemical-definitions">
<div><dt>個人ばく露測定</dt><dd>呼吸域濃度から作業中のばく露の程度を把握し、リスク評価や対策に用います。2026年10月1日から作業環境測定の一部として法令上明確に位置づけられ、該当する測定では実施者の登録区分も確認します。</dd></div>
<div><dt>確認測定</dt><dd>濃度基準値が定められた物質について、リスクアセスメントの結果等から必要と判断した場合に、労働者のばく露の程度を確認する測定です。すべての物質・作業に一律に必要なものではありません。</dd></div>
<div><dt>個人サンプリング法による作業環境測定</dt><dd>労働者に機器を装着しますが、個人の健康リスクそのものではなく作業場を評価する法定の作業環境測定です。C測定・D測定の結果を作業環境評価基準に基づく管理区分の決定に用います。</dd></div>
<div><dt>第3管理区分の保護具選定用測定</dt><dd>改善が困難と判断された第3管理区分の場所で、個別規則に基づく濃度測定を行い、要求防護係数と呼吸用保護具の性能確認につなげます。</dd></div>
</dl>
</section>

<section class="topic-hub__section chemical-section" aria-labelledby="exposure-flow">
<div class="topic-hub__heading chemical-section-heading"><p class="topic-hub__label chemical-section-label">計画から改善まで</p><h2 id="exposure-flow">個人ばく露測定の実務の流れ</h2></div>
<ol class="topic-hub__steps chemical-steps">
<li><span class="chemical-step-number">01</span><span><strong>測定目的と評価基準を決める</strong><small>濃度基準値との比較、対策前後、保護具選定、作業間の差、法令上の必要性のどれを確認するか決めます。</small></span></li>
<li><span class="chemical-step-number">02</span><span><strong>作業内容を事前調査する</strong><small>物質、工程、量、時間、発散源、換気、動き、皮膚接触、保護具、清掃・保守・異常時作業を確認します。</small></span></li>
<li><span class="chemical-step-number">03</span><span><strong>対象となる作業と作業者を選ぶ</strong><small>均等ばく露作業を整理し、高ばく露が想定される作業、最大ばく露労働者、通常を代表する日を検討します。無作為に1人だけ選ぶものではありません。</small></span></li>
<li><span class="chemical-step-number">04</span><span><strong>測定をデザインする</strong><small>物質、採取・分析方法、人数、測定時間、短時間作業、作業記録、定量下限を決めます。</small></span></li>
<li><span class="chemical-step-number">05</span><span><strong>サンプリングを行う</strong><small>採取口を呼吸域へ配置し、適切なポンプ・捕集材を選び、前後の流量、装着状態、作業内容と時間を記録します。</small></span></li>
<li><span class="chemical-step-number">06</span><span><strong>分析・評価する</strong><small>測定濃度、時間加重平均、八時間・短時間濃度基準値、ばらつきと評価基準を確認します。管理濃度とは区別します。</small></span></li>
<li><span class="chemical-step-number">07</span><span><strong>対策と再確認につなげる</strong><small>代替、密閉化、<a href="{{ '/guides/local-exhaust-ventilation-basics/' | relative_url }}">局所排気</a>、全体換気、作業方法・時間、保護具を見直し、対策後に再確認します。</small></span></li>
</ol>
</section>

<section class="topic-hub__section chemical-section" aria-labelledby="published-title">
<div class="topic-hub__heading chemical-section-heading"><p class="topic-hub__label chemical-section-label">関連記事</p><h2 id="published-title">現在読める解説</h2></div>
<ul class="chemical-roadmap">{% for article in site.data.personal_exposure_measurement %}{% if article.status == "published" and article.url %}<li class="chemical-roadmap__item--published"><a href="{{ article.url | relative_url }}"><span>{{ article.section }}</span><strong>{{ article.title }}</strong><p>{{ article.description }}</p><small class="chemical-status chemical-status--published">公開中・記事を読む</small></a></li>{% endif %}{% endfor %}</ul>
</section>

<section class="topic-hub__section chemical-section" aria-labelledby="related-fields"><div class="topic-hub__heading chemical-section-heading"><p class="topic-hub__label chemical-section-label">使い分け</p><h2 id="related-fields">作業環境測定・化学物質管理との関係</h2></div>
<p>個人ばく露測定は、化学物質管理で実際の作業条件におけるばく露を把握する手段の一つです。A・B測定、C・D測定、確認測定、個人ばく露測定、簡易的・予備的な測定は、根拠・目的・必要な精度・評価方法を確認して使い分けます。</p>
<p><a href="{{ '/work-environment-measurement/' | relative_url }}">作業環境測定を基礎から学ぶ</a> ／ <a href="{{ '/chemical-management/' | relative_url }}">化学物質管理を基礎から学ぶ</a></p></section>

<section class="topic-hub__section chemical-section" aria-labelledby="reform-title"><div class="topic-hub__heading chemical-section-heading"><p class="topic-hub__label chemical-section-label">2026年10月1日</p><h2 id="reform-title">個人ばく露測定の制度と実施者要件</h2></div>
<aside class="topic-hub__notice chemical-disclaimer"><strong>依頼時に確認すること</strong><p>作業環境測定法に個人ばく露測定の定義が設けられ、指定作業場や測定方法、測定士・測定機関の登録区分などが整備されました。依頼するときは、測定の根拠条文と目的を確認し、実施者要件を委託先と照合します。</p><p>濃度基準値が適用される物質については、取扱方法や作業条件を踏まえてリスクを見積もります。基準を超えるおそれのある屋内作業を把握した場合は、厚生労働省の技術上の指針に沿って確認測定を行います。</p><p>一定の測定精度を求めない簡易的・予備的な測定の扱いは、厚生労働省の基発0730第2号で確認できます。</p></aside>
<p><a href="{{ '/qa/personal-exposure-measurement-2026/' | relative_url }}"><strong>2026年10月改正の詳しい整理を見る</strong></a> ／ <a href="{{ '/substances/?filter=applied-2026' | relative_url }}"><strong>2026年10月適用の濃度基準値設定物質を絞り込む</strong></a></p>
</section>

<section class="topic-hub__section chemical-section" aria-labelledby="official-title"><div class="topic-hub__heading chemical-section-heading"><p class="topic-hub__label chemical-section-label">根拠を確認</p><h2 id="official-title">一次情報</h2></div>
<div class="topic-hub__links chemical-official-links">
<a href="https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/koyou_roudou/roudoukijun/anzen/an-eihou/index_00001.html"><strong>労働安全衛生法の改正について</strong><span>厚生労働省・2026年10月1日施行の政省令等</span></a>
<a href="https://www.mhlw.go.jp/content/11300000/001742317.pdf"><strong>個人ばく露測定等関係（基発0821第2号）</strong><span>厚生労働省・測定基準、分析実施者、講習</span></a>
<a href="https://www.mhlw.go.jp/content/11300000/001755272.pdf"><strong>濃度基準値等の技術上の指針（基発1001第16号）</strong><span>厚生労働省・2026年10月1日改正。一部は2027年10月1日適用</span></a>
<a href="https://www.mhlw.go.jp/content/11300000/001732756.pdf"><strong>個人ばく露測定等関係（基発0730第2号）</strong><span>厚生労働省</span></a>
<a href="https://jsite.mhlw.go.jp/tottori-roudoukyoku/newpage_02867.html"><strong>個人ばく露測定等関連（令和8年10月～）</strong><span>鳥取労働局</span></a>
<a href="https://www.mhlw.go.jp/web/t_doc?dataId=00tc9363&amp;dataType=1&amp;pageNo=1"><strong>2026年10月適用の濃度基準値告示等</strong><span>厚生労働省・78物質追加</span></a>
<a href="https://www.mhlw.go.jp/web/t_doc?dataId=74087000&amp;dataType=0&amp;pageNo=1"><strong>作業環境測定基準</strong><span>厚生労働省</span></a>
<a href="https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/0000099121_00005.html"><strong>化学物質による労働災害防止のための新たな規制</strong><span>厚生労働省</span></a>
<a href="https://laws.e-gov.go.jp/law/347AC0000000057"><strong>労働安全衛生法</strong><span>e-Gov法令検索</span></a>
<a href="https://laws.e-gov.go.jp/law/350AC0000000028"><strong>作業環境測定法</strong><span>e-Gov法令検索</span></a>
</div></section>

<section class="topic-hub__section chemical-section" aria-labelledby="review-title"><div class="topic-hub__heading chemical-section-heading"><p class="topic-hub__label chemical-section-label">利用上の注意</p><h2 id="review-title">最終確認日と注意事項</h2></div>
<p>制度改正欄の確認日：2026年12月2日。個別の適用は、物質、作業、場所、測定目的に応じて法令、告示、通達、技術上の指針を確認してください。</p></section>
</div>
