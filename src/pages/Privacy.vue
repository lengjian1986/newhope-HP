<script setup>
import PageHeading from '../components/PageHeading.vue'
import PrivacyLink from '../components/PrivacyLink.vue'
import { school } from '../data.js'
</script>

<template>
  <PageHeading title="個人情報の取り扱い" eyebrow="PRIVACY POLICY" description="ニューホープ日本語学校の個人情報保護方針" />
  <article class="container section policy">
    <div class="policy-tools">
      <PrivacyLink class="text-link">プライバシーポリシーを開く</PrivacyLink>
      <time datetime="2026-12-30">2026年12月30日改定</time>
    </div>
    <p>{{ school.company }}が運営する{{ school.name }}（以下「本校」といいます。）は、個人情報の保護に関する法律その他の関係法令を遵守し、本サイトの利用者、入学希望者、学生、卒業生および保護者等の個人情報を次のとおり取り扱います。</p>
    <section>
      <h2>1. お問い合わせと資料請求</h2>
      <p>お問い合わせフォームでは、氏名、メールアドレス、お問い合わせ種別・内容、国・地域（任意）を取得します。これらの情報は、入学やコースに関するご相談への回答、資料の送付、学校見学の日程調整およびこれらに必要な連絡に利用します。</p>
      <p>お問い合わせ欄には、旅券番号、在留カード番号、銀行口座情報などを記入しないでください。出願に必要な書類の提出方法は、別途ご案内します。</p>
    </section>
    <section>
      <h2>2. 出願・入学手続き、留学生の在籍管理と学校生活</h2>
      <p>本校は、次の目的に必要な範囲で個人情報を取得し、利用します。</p>
      <ul>
        <li>入学選考・手続きには、氏名、生年月日、住所、連絡先、学歴、日本語学習歴、面接記録を用います。</li>
        <li>地方出入国在留管理局への在留資格認定証明書交付申請や在留期間更新許可申請等を支援するため、国籍・地域、旅券、在留資格、経費支弁者等の情報を利用します。</li>
        <li>留学生の在籍管理のため、在留期限や出席状況を確認します。入学・休学・退学・卒業等の記録は、地方出入国在留管理局への受入れ開始・終了や在籍状況に関する届出に利用します。</li>
        <li>文部科学省等への日本語教育の実施状況に関する報告が必要な場合は、在籍者数、卒業者数、退学者数等の集計に学籍記録を利用します。</li>
        <li>授業や進路指導、証明書の発行には在籍・出席・成績の記録を、学費の管理には納付記録を、緊急時の連絡には本人や保護者等の連絡先を利用します。</li>
      </ul>
      <p>法令で認められる場合を除き、上記の目的を超えて利用する際は、あらかじめご本人の同意を得ます。広報のために個人を識別できる写真や作品を掲載する際は、掲載先と目的を説明し、事前に同意を得ます。</p>
    </section>
    <section>
      <h2>3. フォームの送信と外部サービス</h2>
      <p>確認画面で「送信する」を押した時点で、入力内容とページの URL が FormSubmit に送られ、本校にメールで届きます。FormSubmit での保存期間は30日間です。本校での保存は第5項のとおりです。</p>
      <p>FormSubmit の運営法人の所在国、データの保存先および具体的な安全管理措置は、公開情報からは確認できていません。フォームを使わず、電話やメールでもご相談いただけます。</p>
      <p>本サイトでは、文字の表示に Google Fonts、地図の表示に Google マップを利用します。読み込み時に IP アドレスやブラウザ情報等が Google に送信されます。地図の表示には Cookie が使われる場合があります。ブラウザで Cookie を制限すると、一部の機能が利用できないことがあります。</p>
      <p><a href="https://formsubmit.co/privacy.pdf">FormSubmit のプライバシーポリシー</a> ／ <a href="https://formsubmit.co/documentation">保存期間の説明</a> ／ <a href="https://policies.google.com/privacy?hl=ja">Google のプライバシーポリシー</a></p>
    </section>
    <section>
      <h2>4. 第三者への提供と業務委託</h2>
      <p>本校は、法令で認められる場合を除き、個人データを第三者に提供する前に、提供先、目的、提供する情報を説明し、ご本人の同意を得ます。進学先への推薦書の送付は、ご本人の意思を確認して行います。</p>
      <p>在留資格の申請を支援する行政書士等の専門家に、申請に必要な書類を提供することがあります。また、ご本人が利用する海外の留学仲介機関に、出願書類の確認や入学手続きの連絡に必要な範囲で、氏名、出願状況、書類の不備等を伝えることがあります。</p>
      <p>申請書類の作成やメール配信等を委託する場合は、委託先を適切に選定し、必要かつ適切な監督を行います。</p>
      <p>委託を含め、外国にある第三者への提供に際して法令上ご本人の同意が必要な場合は、提供先の国名、その国の個人情報保護制度、提供先が講じる保護措置等について法令に従って情報を提供し、事前に同意を得ます。</p>
    </section>
    <section>
      <h2>5. 安全管理と保存期間</h2>
      <p>本校は、個人データの漏えい、滅失又は毀損の防止その他の安全管理のために必要かつ適切な措置を講じます。取扱担当者の限定、教職員への教育、書類の施錠保管、電子データへのアクセス制限等を行います。</p>
      <p>お問い合わせの記録や学籍関係書類は、法令や利用目的に応じて必要な期間保存します。不要になった情報は、遅滞なく安全に消去または廃棄するよう努めます。</p>
    </section>
    <section>
      <h2>6. 開示・訂正・利用停止等のご請求</h2>
      <p>ご本人または代理人は、保有個人データの利用目的の通知、開示、訂正・追加・削除、利用停止・消去、第三者提供の停止および第三者提供記録の開示を請求できます。</p>
      <p>下記窓口まで電話またはメールで、対象となる情報とご希望の手続きをお知らせください。本人確認や代理権の確認に必要な書類と提出方法をご案内し、確認後、法令に従い遅滞なく対応します。ご請求に応じられない場合は、その理由を説明します。</p>
    </section>
    <section>
      <h2>7. 本方針の改定</h2>
      <p>法令や業務内容の変更に応じて本方針を見直し、改定日とともに最新版を本サイトに掲載します。法令上ご本人の同意が必要な変更については、事前に同意を得ます。</p>
    </section>
    <section class="policy-contact">
      <h2>個人情報に関するご相談・苦情受付窓口</h2>
      <p>{{ school.name }}　{{ school.company }}　代表取締役 {{ school.representative }}</p>
      <p>{{ school.address }}</p>
      <p>電話 <a :href="school.phoneHref">{{ school.phone }}</a>　受付時間 {{ school.receptionHours }}（{{ school.closedDays }}を除く）</p>
      <p>メール <a :href="`mailto:${school.email}`">{{ school.email }}</a></p>
    </section>
    <RouterLink to="/contact/" class="text-link">お問い合わせページに戻る →</RouterLink>
  </article>
</template>

<style scoped>
.policy { max-width: 840px; display: grid; gap: 32px; line-break: strict; }
.policy-tools { display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; }
.policy time { color: var(--muted); font-size: 14px; }
.policy h2 { font-size: clamp(20px, 3vw, 24px); margin-bottom: 12px; }
.policy ul { padding-left: 1.4em; line-height: 1.9; }
.policy section > * + * { margin-top: 12px; }
.policy p a { color: var(--blue); text-decoration: underline; text-underline-offset: 3px; }
.policy-contact { padding: 24px; background: var(--pale); border-radius: 10px; }
</style>
