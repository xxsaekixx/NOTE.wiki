## 構成（レイヤー）
上がベースとなり、下にimportしていくほど細かく繊細にかつ強固な設計になっていく。
Foundation(ベース定義)
　∨
Layout(各ページのベース)
　∨
Module(ボタンなどのの流用できるパーツ)
　∨
Page(ページでユニークなものがでたときに)
　∨
Utility(important有、mb:10等)
※一括変換とユニークなもの、それぞれ柔軟に対応できるようにした設計である。

## 詳細（実際にどのようなスタイルシートを格納していくか）

// Foundation(基礎)
@import "foundation/_setting.scss";		変数※Colorなどの定義
@import "foundation/_function.scss";		script(PXの調整など)
@import "foundation/_mixin.scss";		スタイルの使い回し※functionと混合しないように
@import "_sprite.scss";			　　　　　　　　　　　　　　　　gulpfile.js、CSSスプライトなどの管理
@import "foundation/_r-sprite.scss";	　	Retina対応、自作変数
@import "foundation/_base.scss";		スタイルシートのベース定義
@import "foundation/_font.scss";		フォントファミリーなどの定義


// Layout(大元のレイアウト)
@import "layout/_header.scss";
@import "layout/_footer.scss";
@import "layout/_nav.scss";
@import "layout/_body.scss";
@import "layout/_main.scss";
@import "layout/_side.scss";
@import "layout/_information.scss";

// Module(パーツ：ボタンなどの使い回しのきくもの)
 @import "module/_button.scss";
 @import "module/_container.scss";
 @import "module/_lang.scss";
 @import "module/_key.scss";
 @import "module/_h.scss";
 @import "module/_box.scss";
 @import "module/_list.scss";
 @import "module/_title.scss";


// Page（ページならではのユニークなものを定義するときの構成）
 @import "page/_top.scss";
 @import "page/_about.scss";
 @import "page/_coach.scss";
 @import "page/_schedule.scss";
 @import "page/_form.scss";
 @import "page/link.scss";
 @import "page/contact.scss";

// Utility(ユニークの中のユニークな定義（mb:10など）※important導入している、scriptと組み合わせると良い)
@import "tool/utility/_color.scss";
@import "tool/utility/_clearfix.scss";
@import "tool/utility/_padding.scss";
@import "tool/utility/_margin.scss";
@import "tool/utility/_display.scss";
@import "tool/utility/_position.scss";
@import "tool/utility/_list.scss";


## 補足
【_setting.scss】
// 基本のフォント
$_base-font-size: 14px;
$_font-family: "游ゴシック", "Yu Gothic", YuGothic, "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN", "メイリオ", Meiryo, sans-serif;
$_font-family-noto: "Noto Sans JP", $_font-family;
$_line-height: 1.5;

// テキスト色
$_text: #●;
$_text-link: #●;
$_text-link-hover: #●;
$_text-link-visited: #●;

// サイトで使用する色
$_colors: (
	'white': #●,
	'black': #●,
	'dark-gray': #●,
	'bordeaux': #●,
	'gray' : #●,
	'gray2' : #●,
	'light-gray' : #●,
	'green' : #●,
);

// ブレークポイント
$_breakpoint-tab-max: 1024px;
$_breakpoint-sp-max: 750px;

// Other
$_border-radius: ●px;
$opacity: ●;


【_base.scss】
:root {
	font-size: $_base-font-size;
}

html {
	font-family: $_font-family;
``
}

body , html {
	margin:0;
}

body * {
	box-sizing: border-box;
}

h2, h3, h4, h5, h6 {
	&:first-child {
		margin-top: 0;
	}
}

p, ul, ol {
	margin-bottom: 1em;
	&:last-child {
		margin-bottom: 0;
	}
}

img {
	max-width: 100%;
	height: auto;
	vertical-align: bottom;
}

figure {
	text-align: center;
}

a {
	text-decoration: none;
	color: $_text-link;
	img {
		transition: opacity .1s ease;
		border-style: none;
	}
	&:hover {
		text-decoration: underline;
		color: $_text-link-hover;
		img {
			opacity: $opacity;
		}
	}
}
main {
    display: block;
}
a:focus, *:focus { outline:none; }

