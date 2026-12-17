<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#F7F4EC">
<meta name="description" content="アプリde現古館｜広島国語屋本舗 現古館の演習アプリ">
</head>
<body>
<title>アプリde現古館</title>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Shippori+Mincho:wght@500;700&family=Zen+Kaku+Gothic+New:wght@400;500;700&display=swap">
<style>
  :root{
    --paper:#F7F4EC; --paper-raised:#FFFDF7; --ink:#22201C; --ink-soft:#6E665A;
    --ink-faint:#A69C8C; --rule:#DED6C6; --shu:#B34026; --shu-soft:#F0E0D8;
    --ai:#2E4A57; --ai-soft:#DFE8EA;
    --shadow:0 1px 0 rgba(34,32,28,.04), 0 6px 18px -12px rgba(34,32,28,.35);
    color-scheme:light;
  }
  @media (prefers-color-scheme:dark){
    :root:not([data-theme="light"]){
      --paper:#16161A; --paper-raised:#1E1E23; --ink:#EBE5DA; --ink-soft:#A49C90;
      --ink-faint:#6C6559; --rule:#33323A; --shu:#E27B5E; --shu-soft:#3A2622;
      --ai:#8FB6C4; --ai-soft:#22323A;
      --shadow:0 1px 0 rgba(0,0,0,.3), 0 8px 20px -14px rgba(0,0,0,.8);
      color-scheme:dark;
    }
  }
  :root[data-theme="dark"]{
    --paper:#16161A; --paper-raised:#1E1E23; --ink:#EBE5DA; --ink-soft:#A49C90;
    --ink-faint:#6C6559; --rule:#33323A; --shu:#E27B5E; --shu-soft:#3A2622;
    --ai:#8FB6C4; --ai-soft:#22323A;
    --shadow:0 1px 0 rgba(0,0,0,.3), 0 8px 20px -14px rgba(0,0,0,.8);
    color-scheme:dark;
  }

  *{box-sizing:border-box;}
  body{
    background:var(--paper); color:var(--ink); margin:0;
    font-family:"Zen Kaku Gothic New","Hiragino Sans","Yu Gothic",system-ui,sans-serif;
    font-size:16px; line-height:1.75; -webkit-text-size-adjust:100%; -webkit-font-smoothing:antialiased;
  }
  .wrap{
    max-width:620px; margin:0 auto;
    padding-inline:16px;
    padding-block:calc(22px + env(safe-area-inset-top,0px)) calc(48px + env(safe-area-inset-bottom,0px));
    display:flex; flex-direction:column; gap:20px;
  }
  .mincho{font-family:"Shippori Mincho","Hiragino Mincho ProN","Yu Mincho",serif;}

  .masthead{border-bottom:1px solid var(--rule); padding-bottom:12px;
    display:flex; align-items:baseline; justify-content:space-between; gap:12px;}
  .masthead h1{font-family:"Shippori Mincho","Hiragino Mincho ProN",serif;
    font-weight:700; font-size:25px; margin:0; letter-spacing:.06em;
    cursor:pointer; transition:color .12s ease;}
  .masthead h1:hover{color:var(--shu);}
  .masthead .crumb{font-size:12px; color:var(--ink-faint); letter-spacing:.1em; white-space:nowrap;}

  /* ---- 大扉 ---- */
  .gates{display:flex; flex-direction:column; gap:12px;}
  .gate{
    appearance:none; font:inherit; cursor:pointer; text-align:left; width:100%;
    background:var(--paper-raised); color:inherit;
    border:1px solid var(--rule); border-left:3px solid var(--shu); border-radius:2px;
    padding:20px; box-shadow:var(--shadow);
    display:flex; flex-direction:column; gap:4px;
    transition:border-color .15s ease, transform .15s ease;
  }
  .gate:hover{border-color:var(--shu); transform:translateY(-1px);}
  .gate .t{font-family:"Shippori Mincho",serif; font-size:23px; font-weight:700; letter-spacing:.1em;}
  .gate .d{font-size:13px; color:var(--ink-soft);}
  .gate .n{font-size:11.5px; color:var(--ink-faint); letter-spacing:.06em;}

  /* ---- 一覧 ---- */
  .modes{display:grid; grid-template-columns:1fr 1fr; border:1px solid var(--rule); border-radius:2px; overflow:hidden;}
  .modes button{appearance:none; font:inherit; cursor:pointer; background:var(--paper-raised);
    color:var(--ink-soft); border:0; padding:14px 8px; font-size:15px; letter-spacing:.04em;}
  .modes button + button{border-left:1px solid var(--rule);}
  .modes button[aria-selected="true"]{background:var(--shu); color:#FFF8F4; font-weight:700;}
  :root[data-theme="dark"] .modes button[aria-selected="true"]{color:#1A100D;}
  @media (prefers-color-scheme:dark){
    :root:not([data-theme="light"]) .modes button[aria-selected="true"]{color:#1A100D;}
  }

  .setgrid{display:grid; grid-template-columns:repeat(2,1fr); gap:10px;}
  @media (max-width:430px){.setgrid{grid-template-columns:1fr;}}
  .setgrid.tight{grid-template-columns:repeat(2,1fr);}
  .setgrid.tight .setcard{padding:12px 14px;}
  .setgrid.tight .setcard .no{font-size:18px;}
  .setcard{
    appearance:none; text-align:left; cursor:pointer; font:inherit;
    background:var(--paper-raised); color:inherit;
    border:1px solid var(--rule); border-radius:3px; padding:15px 16px;
    display:flex; flex-direction:column; gap:2px; box-shadow:var(--shadow);
    transition:border-color .15s ease, transform .15s ease;
  }
  .setcard:hover{border-color:var(--shu); transform:translateY(-1px);}
  .setcard .no{font-family:"Shippori Mincho",serif; font-size:19px; font-weight:700; letter-spacing:.06em;}
  .setcard .range{font-size:12.5px; color:var(--ink-faint); font-variant-numeric:tabular-nums; letter-spacing:.06em;}
  .setcard .best{font-size:12.5px; color:var(--shu); min-height:1.4em;}

  .examcard{
    appearance:none; text-align:left; cursor:pointer; font:inherit; width:100%;
    background:var(--paper-raised); color:inherit;
    border:1px solid var(--rule); border-left:3px solid var(--shu); border-radius:2px;
    padding:16px; display:flex; justify-content:space-between; align-items:center; gap:14px;
    box-shadow:var(--shadow);
  }
  .examcard:hover{border-color:var(--shu);}
  .examcard .t{font-family:"Shippori Mincho",serif; font-size:19px; font-weight:700; letter-spacing:.08em;}
  .examcard .d{font-size:12.5px; color:var(--ink-faint);}
  .examcard .r{font-size:12.5px; color:var(--shu); text-align:right; flex:0 0 auto;}

  /* ---- 出題 ---- */
  .bar{display:flex; align-items:center; justify-content:space-between; gap:12px; font-size:12.5px; color:var(--ink-soft);}
  .bar .count{font-variant-numeric:tabular-nums; letter-spacing:.08em;}
  .track{height:2px; background:var(--rule); border-radius:2px; overflow:hidden;}
  .track > i{display:block; height:100%; background:var(--shu); transition:width .25s ease;}

  .prompt{
    background:var(--paper-raised); border:1px solid var(--rule); border-left:3px solid var(--shu);
    border-radius:2px; padding:22px 18px; box-shadow:var(--shadow);
  }
  .prompt .label{font-size:12px; letter-spacing:.18em; color:var(--ink-faint); margin-bottom:10px;}
  .prompt .body{
    font-family:"Shippori Mincho","Hiragino Mincho ProN",serif;
    font-size:21px; line-height:1.95; font-weight:500; margin:0; text-wrap:balance;
  }
  .prompt .body .hl{color:var(--shu); font-weight:700; border-bottom:2px solid var(--shu); padding-bottom:1px;}
  .prompt .body .jo{background:var(--shu-soft); border-bottom:2px solid var(--shu); padding:1px 2px;}
  .prompt .sub{font-size:13px; color:var(--ink-soft); margin-top:12px; line-height:1.7;}
  .prompt .sub b{font-family:"Shippori Mincho",serif; font-size:16px; color:var(--ink);}
  .prompt .src{font-size:11.5px; color:var(--faint); letter-spacing:.08em; margin-bottom:4px;}
  .prompt .body.long{font-size:17.5px; line-height:1.95; text-wrap:pretty;}
  .bs{text-decoration:underline; text-decoration-color:var(--shu); text-decoration-thickness:2px;
    text-underline-offset:5px; font-weight:700;}
  .choice .word.sent{font-size:16.5px; line-height:1.7; font-weight:500; letter-spacing:0;}
  .choice.on{border-color:var(--ai); background:var(--ai-soft);}

  .gap.on{color:var(--ai); background:var(--ai-soft); font-weight:700; border-bottom:0;}
  .gap.ansmark{color:var(--shu); background:var(--shu-soft); font-weight:700; border-bottom:0;}
  .gap.ng{color:var(--ai); background:var(--ai-soft); text-decoration:line-through; border-bottom:0;}
  .prompt .qtext{font-size:14px; color:var(--ink-soft); margin:0 0 12px; line-height:1.7;}
  .lb{display:inline-block; font-family:"Zen Kaku Gothic New",sans-serif; font-size:.62em; font-weight:700;
    color:var(--ai); border:1px solid var(--ai); border-radius:2px; padding:0 4px; margin:0 2px;
    line-height:1.4; vertical-align:.25em;}
  .choice .word .bs{text-underline-offset:4px;}
  .choice:disabled .word .bs{text-decoration-color:currentColor;}
  .part{display:flex; flex-direction:column; gap:10px;}
  .part + .part{border-top:1px dashed var(--rule); padding-top:16px;}
  .parthead{font-size:14px; color:var(--ink); line-height:1.7;}
  .pno{display:inline-block; font-weight:700; color:var(--shu); margin-right:8px; font-variant-numeric:tabular-nums;}
  .partfb{display:flex; flex-direction:column; gap:4px;}
  .partfb + .partfb{border-top:1px dashed var(--rule); padding-top:10px; margin-top:4px;}
  .partfb.ng .pno{color:var(--ai);}
  .verdict .head .tally{font-family:"Zen Kaku Gothic New",sans-serif; font-size:13px; font-weight:700;
    color:var(--ink-soft); margin-left:10px; font-variant-numeric:tabular-nums;}
  .box{display:inline-block; border:1.5px solid var(--shu); border-radius:2px; padding:0 5px; margin:0 2px;
    font-weight:700; color:var(--shu);}
  .conjtable.two{grid-template-columns:max-content minmax(5.4em,9em) minmax(5.4em,9em);}
  @media (max-width:370px){
    .conjtable.two{grid-template-columns:max-content minmax(0,1fr) minmax(0,1fr); width:100%;}
    .conjtable.two .cv{padding:3px 4px; gap:3px;}
    .conjtable.two .ck{padding:9px 7px;}
  }
  .conjtable .hd{padding:6px 8px; font-size:11.5px; color:var(--ink-faint); text-align:center;
    border-bottom:1px solid var(--rule); background:var(--shu-soft);}
  .conjtable .hd:first-child{background:transparent; border-right:1px solid var(--rule);}
  .conjtable.two .cv + .cv{border-left:1px solid var(--rule);}
  .conjtable{display:grid; grid-template-columns:max-content minmax(6.5em,10em);
    border:1px solid var(--rule); border-radius:2px; overflow:hidden;
    width:max-content; max-width:100%; background:var(--paper);}
  .conjtable .ck{display:flex; align-items:center; white-space:nowrap;
    padding:9px 12px; font-size:12.5px; color:var(--ink-soft);
    border-bottom:1px solid var(--rule); border-right:1px solid var(--rule); min-width:0;}
  .conjtable .cv{display:flex; align-items:center; gap:6px; padding:3px 8px; min-width:0;
    border-bottom:1px solid var(--rule);}
  .conjtable .ck.last, .conjtable .cv.last{border-bottom:0;}
  .conjtable .cin{width:100%; min-width:0; text-align:center; padding:6px 2px;
    border:0; border-bottom:1.5px solid transparent; background:transparent;}
  .conjtable .cin:focus{border-bottom-color:var(--ai);}
  .prompt .hint{font-size:12px; color:var(--ink-faint); margin:-4px 0 10px; line-height:1.6;}
  .imilist{display:flex; flex-direction:column; gap:10px;}
  .cell{display:flex; align-items:center; gap:8px; background:var(--paper);
    border:1px solid var(--rule); border-radius:2px; padding:8px 10px;}
  .cell .ck{flex:0 0 auto; font-size:12px; color:var(--ink-faint); min-width:3.6em; letter-spacing:.04em;}
  .imilist .cell .ck{min-width:1.4em; text-align:center;}
  .cin,.iin{flex:1 1 auto; min-width:0; font:inherit; font-family:"Shippori Mincho",serif; font-size:18px;
    background:transparent; border:0; border-bottom:1.5px solid var(--rule); color:var(--ink); padding:4px 2px;}
  .cin:focus,.iin:focus{outline:none; border-bottom-color:var(--ai);}
  .cin.in-ok,.iin.in-ok{border-bottom-color:var(--shu); color:var(--shu);}
  .cin.in-ng,.iin.in-ng{border-bottom-color:var(--ai); color:var(--ai);}
  .kakelist{display:flex; flex-direction:column; gap:10px;}
  .kakerow{display:flex; align-items:center; gap:8px; padding:8px 10px; min-width:0;
    background:var(--raised); border:1px solid var(--rule); border-radius:2px;}
  .kakerow .to{flex:0 0 auto; font-size:14px; color:var(--ink-soft);}
  .kakerow .iin{text-align:center;}
  .fb{flex:0 0 auto; display:flex; align-items:center; gap:6px;}
  .fb .mk{font-family:"Shippori Mincho",serif; font-size:16px; font-weight:700;}
  .fb .mk.ok{color:var(--shu);} .fb .mk.ng{color:var(--ai);}
  .fb .ans{font-family:"Shippori Mincho",serif; font-size:15px; color:var(--shu);}
  .verdict .why{font-size:13.5px; color:var(--ink); line-height:1.75;}

  /* 句切れ：和歌＋切れ目 */
  .waka{font-family:"Shippori Mincho",serif; font-size:20px; line-height:2.3;
    display:flex; flex-wrap:wrap; align-items:center; margin:0;}
  .waka .ku{padding:0 1px;}
  .gap{
    appearance:none; font:inherit; cursor:pointer; background:transparent; color:var(--ink-faint);
    border:0; border-bottom:1px dotted var(--ink-faint);
    min-width:30px; height:34px; margin:0 2px; padding:0;
    font-size:19px; line-height:1; border-radius:2px;
  }
  .gap:hover{background:var(--shu-soft);}
  .gap:disabled{cursor:default;}

  .choices{display:flex; flex-direction:column; gap:8px;}
  .choice{
    appearance:none; font:inherit; cursor:pointer; text-align:left;
    background:var(--paper-raised); color:inherit;
    border:1px solid var(--rule); border-radius:2px;
    padding:15px 16px; min-height:58px; display:flex; align-items:center; gap:12px;
    transition:border-color .12s ease, background .12s ease;
  }
  .choice:hover:not(:disabled){border-color:var(--ai);}
  .choice:disabled{cursor:default;}
  .choice .mark{flex:0 0 auto; width:26px; height:26px; border-radius:50%;
    border:1px solid var(--rule); display:grid; place-items:center;
    font-size:13px; color:var(--ink-faint); font-variant-numeric:tabular-nums;}
  .choice .word{font-family:"Shippori Mincho",serif; font-size:21px; font-weight:500; letter-spacing:.02em;}
  .choice .word small{font-family:"Zen Kaku Gothic New",sans-serif; font-size:13px; color:var(--ink-soft); margin-left:8px;}
  .choice.is-right{border-color:var(--shu); background:var(--shu-soft);}
  .choice.is-right .mark{border-color:var(--shu); color:var(--shu);}
  .choice.is-wrong{border-color:var(--ai); background:var(--ai-soft); opacity:.85;}
  .choice.is-dim{opacity:.45;}

  /* 縁語：語札 */
  .chips{display:flex; flex-wrap:wrap; gap:8px;}
  .chip{
    appearance:none; font:inherit; cursor:pointer;
    font-family:"Shippori Mincho",serif; font-size:19px;
    background:var(--paper-raised); color:inherit;
    border:1px solid var(--rule); border-radius:2px; padding:10px 14px; min-height:48px;
    transition:border-color .12s ease, background .12s ease;
  }
  .chip:hover:not(:disabled){border-color:var(--ai);}
  .chip.on{border-color:var(--ai); background:var(--ai-soft); font-weight:700;}
  .chip.right{border-color:var(--shu); background:var(--shu-soft); color:var(--shu); font-weight:700;}
  .chip.miss{border-color:var(--shu); border-style:dashed; color:var(--shu);}
  .chip.bad{border-color:var(--ai); background:var(--ai-soft); text-decoration:line-through; opacity:.7;}
  .chip:disabled{cursor:default;}

  .verdict{border-top:1px solid var(--rule); padding-top:14px; display:flex; flex-direction:column; gap:6px;}
  .verdict .head{font-family:"Shippori Mincho",serif; font-size:18px; font-weight:700; letter-spacing:.1em;}
  .verdict.ok .head{color:var(--shu);}
  .verdict.ng .head{color:var(--ai);}
  .verdict .head .tap{font-family:"Zen Kaku Gothic New",sans-serif; font-size:11.5px; font-weight:400;
    letter-spacing:.08em; color:var(--ink-faint); margin-left:10px;}
  .verdict .gloss{font-size:14.5px; color:var(--ink-soft);}
  .verdict .gloss b{font-family:"Shippori Mincho",serif; font-weight:700; color:var(--ink); font-size:16px;}
  .verdict .filled{font-family:"Shippori Mincho",serif; font-size:16px; color:var(--ink); line-height:1.9;}
  .verdict .filled em{font-style:normal; font-weight:700; color:var(--shu);}
  .verdict .note{font-size:12.5px; color:var(--ink-faint); line-height:1.7;}
  .countdown{height:2px; background:var(--rule); border-radius:2px; overflow:hidden; margin-top:4px;}
  .countdown > i{display:block; height:100%; width:100%; background:var(--shu); transform-origin:left center;}
  .verdict.ng .countdown > i{background:var(--ai);}
  .countdown.run > i{animation:drain linear forwards; animation-duration:var(--dur,1s);}
  @keyframes drain{from{transform:scaleX(1);} to{transform:scaleX(0);}}

  /* ---- 結果 ---- */
  .score{background:var(--paper-raised); border:1px solid var(--rule); border-radius:2px;
    padding:20px; text-align:center; box-shadow:var(--shadow);}
  .score.pass{border-color:var(--shu); border-width:2px;}
  .score .stamp{font-family:"Shippori Mincho",serif; font-size:22px; font-weight:700; letter-spacing:.3em; margin-bottom:4px;}
  .score .stamp.y{color:var(--shu);} .score .stamp.n{color:var(--ai);}
  .score .n{font-family:"Shippori Mincho",serif; font-size:44px; font-weight:700; line-height:1.2; font-variant-numeric:tabular-nums;}
  .score .n small{font-size:18px; color:var(--ink-faint); font-weight:500;}
  .score .caption{font-size:12.5px; color:var(--ink-soft); letter-spacing:.06em;}
  .hktable{grid-template-columns:max-content repeat(2,minmax(6em,9em)) !important;}
  .hktable .cv + .cv{border-left:1px solid var(--rule);}
  .hktable .ck{font-size:15px;}
  @media (max-width:520px){
    .hktable{grid-template-columns:max-content repeat(2,minmax(0,1fr)) !important; width:100%;}
    .hktable .cv{padding:3px 3px; gap:2px;}
    .hktable .ck{padding:8px 6px; font-size:14px;}
    .hktable .cin{font-size:16px;}
  }
  .hkno{font-size:10px; color:var(--shu); margin-left:1px; font-weight:700;}
  .kreveal{min-height:3.9em; letter-spacing:.06em;}
  .vwrap{position:relative; width:100%; aspect-ratio:16/9; background:#000; border-radius:4px; overflow:hidden;}
  .vwrap iframe{position:absolute; inset:0; width:100%; height:100%; border:0;}
  .vrow{text-align:left;}
  .iin[data-w]{width:100%; max-width:none; text-align:left; font-size:16px;}
  .setcard:disabled{opacity:.45; cursor:default;}
  .sectitle{font-size:11.5px; letter-spacing:.2em; color:var(--ink-faint);}
  .misslist{display:flex; flex-direction:column; border-top:1px solid var(--rule);}
  .missrow{padding:11px 2px; border-bottom:1px solid var(--rule); display:flex; flex-direction:column; gap:2px;}
  .missrow .w{font-family:"Shippori Mincho",serif; font-size:18px; font-weight:700;}
  .missrow .m{font-size:13.5px; color:var(--ink-soft);}

  .actions{display:flex; flex-wrap:wrap; gap:8px;}
  .btn{appearance:none; font:inherit; cursor:pointer; border:1px solid var(--rule);
    background:var(--paper-raised); color:inherit; border-radius:2px;
    padding:12px 18px; font-size:15px; letter-spacing:.04em;
    transition:border-color .12s ease, color .12s ease;}
  .btn:hover{border-color:var(--shu); color:var(--shu);}
  .btn.primary{background:var(--shu); border-color:var(--shu); color:#FFF8F4;}
  :root[data-theme="dark"] .btn.primary{color:#1A100D;}
  @media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .btn.primary{color:#1A100D;}}
  .btn.primary:hover{filter:brightness(1.06); color:#FFF8F4;}
  :root[data-theme="dark"] .btn.primary:hover{color:#1A100D;}
  .btn:disabled{opacity:.4; cursor:default;}

  :focus-visible{outline:2px solid var(--ai); outline-offset:2px;}
  @media (prefers-reduced-motion:reduce){*{transition:none!important; animation:none!important;}}
  .fade{animation:fade .22s ease;}
  @keyframes fade{from{opacity:0; transform:translateY(3px);} to{opacity:1; transform:none;}}
  @media (min-width:700px){
    body{font-size:15px;}
    .prompt .body{font-size:20px;}
    .choice .word{font-size:20px;}
  }
</style>

<div class="wrap">
  <header class="masthead">
    <h1 class="mincho" id="brand" role="button" tabindex="0" title="トップページへ戻る">アプリde現古館</h1>
    <span class="crumb" id="crumb"></span>
  </header>
  <main id="stage"></main>
</div>

<script src="videos.js"></script>
<script src="admin-key.js"></script>
<script>
/* ==================== 語彙 ==================== */
const WORDS = [
 {n:141,w:"主宰",y:"しゅさい",m:"中心に立って物事を取りしきること",s:"この研究会を［　］しているのは、定年後も現場を離れない老教授である。"},
 {n:142,w:"嚆矢",y:"こうし",m:"物事のはじめ。最初",s:"彼の論文は、この分野における実証研究の［　］とされている。"},
 {n:143,w:"碩学",y:"せきがく",m:"学識が広く深い人。大学者",s:"三十年にわたり古文書を読み続けた［　］の言葉には、やはり重みがある。"},
 {n:144,w:"鑑賞",y:"かんしょう",m:"芸術作品を味わい、楽しむこと",s:"美術館では、急ぎ足で見て回るより一点を長く［　］したほうがよい。"},
 {n:145,w:"享受",y:"きょうじゅ",m:"十分に受け取って味わい楽しむこと",s:"我々が今の便利さを［　］できるのは、先人の苦心のおかげである。"},
 {n:146,w:"原風景",y:"げんふうけい",m:"心の奥にあって原体験を呼び起こす情景",s:"祖父の家の裏にあった雑木林は、私の［　］として今も残っている。"},
 {n:147,w:"漂泊",y:"ひょうはく",m:"あてもなくさまよい流れること",s:"定住を捨て、［　］の旅に生きた歌人の心情を読み取りたい。"},
 {n:148,w:"風雅",y:"ふうが",m:"上品で優美なこと。また、詩歌の道",s:"庭の一隅に苔を置くだけで、そこに［　］な趣が生まれる。"},
 {n:149,w:"美意識",y:"びいしき",m:"美を感じ取る心のはたらき",s:"余白を恐れないところに、この国の［　］があらわれている。"},
 {n:150,w:"賞揚",y:"しょうよう",m:"ほめあげること",s:"戦時下では、自己犠牲がしばしば美徳として［　］された。"},
 {n:151,w:"換言",y:"かんげん",m:"言い換えること",s:"情報が多いほど選べなくなる。［　］すれば、自由は負担にもなる。"},
 {n:152,w:"レトリック",y:"",m:"修辞。言葉を巧みに用いる技法",s:"政治家の演説は、中身よりも［　］の巧みさで記憶される。"},
 {n:153,w:"メタファー",y:"",m:"隠喩。「ようだ」などを使わないたとえ",s:"「人生は旅だ」という表現は、旅を用いた［　］である。"},
 {n:154,w:"ステレオタイプ",y:"",m:"型にはまった見方や表現。紋切り型",s:"「理系の人間は無口だ」という見方は、根拠のない［　］にすぎない。"},
 {n:155,w:"アナロジー",y:"",m:"類似をもとにした推論。類推",s:"生物の進化と言語の変化を重ねる［　］には、やはり限界もある。"},
 {n:156,w:"メタ〜",y:"",m:"「超えた」「一段高い次元の」を表す語",s:"自分の考え方そのものを考えることを、［　］認知と呼ぶ。"},
 {n:157,w:"ジャンル",y:"",m:"分野、種類、部門",s:"落語は話芸という［　］の中でも、とりわけ聞き手を選ばない。"},
 {n:158,w:"ドキュメンタリー",y:"",m:"事実をそのまま記録・構成した作品",s:"演出を排し、漁師の一年をただ追った［　］が高く評価された。"},
 {n:159,w:"アンソロジー",y:"",m:"すぐれた詩文を選んで編んだ作品集",s:"昭和の短編小説を集めた［　］を、入門書として勧めたい。"},
 {n:160,w:"サブカルチャー",y:"",m:"主流の伝統文化に属さない独自の文化",s:"漫画はかつて［　］と見なされたが、今や研究の対象である。"},
 {n:161,w:"ナンセンス",y:"",m:"意味をなさないこと。ばかばかしいこと",s:"議論の前提が誤っている以上、そこから出た結論は［　］である。"},
 {n:162,w:"パロディー",y:"",m:"既存の作品や作風をもじった作品",s:"名画の構図をそのまま広告に用いた［　］が話題を呼んだ。"},
 {n:163,w:"テクスト",y:"",m:"原文、原典。読まれる対象としての文章",s:"作者の意図を離れ、［　］そのものから意味を読み取る立場もある。"},
 {n:164,w:"コンテクスト",y:"",m:"文脈。前後の関係や背景・状況",s:"同じ「けっこうです」も、［　］によって肯定にも否定にもなる。"},
 {n:165,w:"オリジナル",y:"",m:"独創的なもの。原作、原型",s:"模写を重ねた末に、ようやく自分の［　］な作風に至った。"},
 {n:166,w:"パースペクティブ",y:"",m:"遠近法。ものの見方の枠組み",s:"経済だけでなく環境という［　］から、開発の是非を問い直す。"},
 {n:167,w:"モノローグ",y:"",m:"独白。ひとりごと",s:"舞台の中央に立った主人公が、長い［　］を語り始めた。"},
 {n:168,w:"プリミティブ",y:"",m:"原始的、素朴。根源的",s:"土偶の造形には、理屈を超えた［　］な力強さがある。"},
 {n:169,w:"ニュアンス",y:"",m:"わずかな差異。微妙な色合い",s:"「やや」と「少し」では、伝わる［　］が微妙に異なる。"},
 {n:170,w:"アウラ",y:"",m:"人や物から発せられる独特の雰囲気",s:"複製では決して写し取れない［　］が、実物の絵にはある。"},
 {n:171,w:"アイロニー",y:"",m:"皮肉、反語、風刺",s:"効率を求めた末に時間を失うとは、なんという［　］であろうか。"},
 {n:172,w:"クライマックス",y:"",m:"頂点、最高潮",s:"物語の［　］で、対立していた二人がついに向き合う。"},
 {n:173,w:"ロマンチシズム",y:"",m:"現実を離れ空想や感傷を好む態度",s:"理性偏重への反発から、感情を重んじる［　］が生まれた。"},
 {n:174,w:"エキゾチシズム",y:"",m:"異国情緒、異国趣味",s:"明治期に西洋人が描いた日本像には、［　］が色濃く漂う。"},
 {n:175,w:"ニヒリズム",y:"",m:"虚無主義",s:"何をしても意味などないという［　］に、若者は陥りやすい。"},
 {n:176,w:"アナクロニズム",y:"",m:"時代錯誤。時代遅れの人や物",s:"江戸時代の場面に腕時計が映り込むのは、明らかな［　］である。"},
 {n:177,w:"デカダンス",y:"",m:"退廃的な傾向",s:"世紀末の芸術には、滅びゆくものを美とする［　］の気分が漂う。"},
 {n:178,w:"神話",y:"しんわ",m:"根拠もなく絶対と信じられている事柄",s:"経済は成長し続けるという［　］は、すでに崩れている。"},
 {n:179,w:"偶像",y:"ぐうぞう",m:"崇拝やあこがれの対象となるもの",s:"大衆にとって彼はもはや一人の歌手ではなく、［　］であった。"},
 {n:180,w:"崇拝",y:"すうはい",m:"あがめうやまうこと",s:"祖先を［　］する習慣は、今も各地の祭りに残っている。"},
 {n:181,w:"啓示",y:"けいじ",m:"神が真理をあらわし示すこと",s:"長い修行の果てに、彼は［　］を受けたかのように語り始めた。"},
 {n:182,w:"摂理",y:"せつり",m:"自然界を支配し統べる法則",s:"生き物が老いて死ぬのは、避けがたい自然の［　］である。"},
 {n:183,w:"彼岸",y:"ひがん",m:"悟りに達した理想の世界",s:"現世の苦しみを離れた［　］を、人々は花の咲く岸に思い描いた。"},
 {n:184,w:"禁忌",y:"きんき",m:"してはならぬこととして禁じること",s:"その村では、山の頂に立ち入ることが長く［　］とされてきた。"},
 {n:185,w:"土俗",y:"どぞく",m:"その土地固有の風俗・習慣",s:"都市化の中で、祭礼に残る［　］的な信仰が失われつつある。"},
 {n:186,w:"無常",y:"むじょう",m:"万物は絶えず変化し、定まらないということ",s:"散る桜を惜しむ心の底には、世の［　］への感覚がある。"},
 {n:187,w:"帰依",y:"きえ",m:"仏の教えを信じ、その力にすがること",s:"戦乱を逃れた人々は、争いを説かぬ教えに［　］していった。"},
 {n:188,w:"晴（ハレ）",y:"はれ",m:"晴れがましい時や場。非日常",s:"正月や婚礼は、日常と区別された［　］の日である。"},
 {n:189,w:"唯物論",y:"ゆいぶつろん",m:"物質こそ根源であり、精神はそれに規定されるとする説",s:"意識も脳という物質の働きにすぎないとする［　］の立場をとる。"},
 {n:190,w:"弁証法",y:"べんしょうほう",m:"対立や矛盾を乗り越え、より高い総合へ進む思考法",s:"対立する二つの主張を統合して先へ進むのが、［　］的な思考である。"},
 {n:191,w:"昇華",y:"しょうか",m:"ある状態から、より高度な状態へ高められること",s:"満たされぬ思いを創作へと［　］させた画家は、少なくない。"},
 {n:192,w:"表象",y:"ひょうしょう",m:"心に思い描かれる具体的な像",s:"「ふるさと」という語が心に呼び起こす［　］は、人ごとに違う。"},
 {n:193,w:"捨象",y:"しゃしょう",m:"考察の際、本質的でない性質を取り除くこと",s:"地図は土地の細部を［　］することで、はじめて役に立つ。"},
 {n:194,w:"二元論",y:"にげんろん",m:"世界が対立する二つの原理から成るとする考え",s:"心と体を切り離す［　］では、説明のつかない現象がある。"},
 {n:195,w:"決定論",y:"けっていろん",m:"あらゆる事象はあらかじめ定まっているとする論",s:"人の性格は遺伝ですべて決まるという［　］には、反論も多い。"},
 {n:196,w:"因果律",y:"いんがりつ",m:"同じ原因からは必ず同じ結果が生じるという法則",s:"実験が成り立つのは、自然が［　］に従うと信じるからである。"},
 {n:197,w:"現象学",y:"げんしょうがく",m:"ものと現象の関係から認識の成り立ちを考える方法",s:"見えたままの経験に立ち戻ろうとするのが、［　］の方法である。"},
 {n:198,w:"記号",y:"きごう",m:"ある文化の中で定まった意味を担うもの",s:"赤信号は「止まれ」を意味する［　］として共有されている。"},
 {n:199,w:"自我",y:"じが",m:"他と区別された自分自身。自己意識",s:"思春期には、他者との違いを通じて［　］が形づくられる。"},
 {n:200,w:"間〜",y:"かん〜",m:"〜が相互に関係づけられ、共有されているさま",s:"私とあなたの間で意味が共有される場を、［　］主観性と呼ぶ。"},
 {n:201,w:"思弁",y:"しべん",m:"経験によらず、理性のみで考えること",s:"観察を欠いた［　］だけでは、自然科学は成り立たない。"},
 {n:202,w:"命題",y:"めいだい",m:"判断の内容を言語や記号で表したもの",s:"「すべての金属は電気を通す」という［　］を検証する。"},
 {n:203,w:"前提",y:"ぜんてい",m:"ある事柄が成り立つために必要な条件",s:"議論がかみ合わないのは、互いの［　］が違うからである。"},
 {n:204,w:"属性",y:"ぞくせい",m:"そのものが本来もつ性質・特徴",s:"「水に溶ける」は、その物質のもつ一つの［　］である。"},
 {n:205,w:"概念",y:"がいねん",m:"ある事物についての大まかな認識内容",s:"「自由」という［　］は、時代によって中身を変えてきた。"},
 {n:206,w:"包摂",y:"ほうせつ",m:"一つにまとめて取り込むこと",s:"犬も猫も、「哺乳類」という語のもとに［　］される。"},
 {n:207,w:"敷衍",y:"ふえん",m:"意味や趣旨を押し広げて詳しく説明すること",s:"結論だけでは伝わらぬゆえ、例を挙げて［　］して説明する。"},
 {n:208,w:"実存主義",y:"じつぞんしゅぎ",m:"個人としての人間の主体的な存在を重んじる思想",s:"人は自ら選ぶことによって自分になる、とするのが［　］である。"},
 {n:209,w:"資本主義",y:"しほんしゅぎ",m:"利益を得るため、資本家が労働者を雇い品物を生産する経済体制",s:"利潤の追求を原動力とする［　］は、同時に格差も生み出してきた。"},
 {n:210,w:"民主主義",y:"みんしゅしゅぎ",m:"人民みずからが権力をもって行う支配",s:"面倒な手続きを踏むことこそ、［　］の強みでもある。"},
 {n:211,w:"市場主義",y:"しじょうしゅぎ",m:"経済を自由な市場に委ねるのがよいとする考え",s:"規制を減らし競争に委ねよという［　］が、九十年代を覆った。"},
 {n:212,w:"原理主義",y:"げんりしゅぎ",m:"現状を堕落とみなし、宗教の根本の教えに立ち戻ろうとする考え",s:"教典の字句どおりの実践を求める［　］が、各地で勢いを増している。"},
 {n:213,w:"合理化",y:"ごうりか",m:"無駄を省いて効率よくすること。また、もっともらしい理屈をつけること",s:"遅刻を渋滞のせいにするのは、都合のよい［　］にすぎない。"},
 {n:214,w:"両義",y:"りょうぎ",m:"二つの意味をもつこと",s:"「やさしい」は易しいとも優しいとも読める、［　］的な語である。"},
 {n:215,w:"葛藤",y:"かっとう",m:"争い、もめごと。相反する要求に挟まれた心理状態",s:"進学か就職かで、彼は長いあいだ［　］を抱えていた。"},
 {n:216,w:"典型的",y:"てんけいてき",m:"同類の中で最もその特徴を表しているさま",s:"朝食を抜き夜更かしを続けるのは、［　］な生活の乱れである。"}
];
const SETS = [];
for (let i = 0; i < WORDS.length; i += 10) SETS.push(WORDS.slice(i, i + 10));

/* ==================== 和歌の修辞法 ==================== */
/* 句切れ：k=五句、at=切れ目（0:初句 1:二句 2:三句 3:四句）、m=根拠記号 */
const KUGIRE = [
 {k:["春過ぎて","夏来にけらし","白妙の","衣ほすてふ","天の香具山"],at:1,m:"ア",w:"「けらし」＝終止形"},
 {k:["わが庵は","都のたつみ","しかぞすむ","世をうぢ山と","人はいふなり"],at:2,m:"イ",w:"「ぞ」—「すむ」（連体形）"},
 {k:["花の色は","移りにけりな","いたづらに","わが身世にふる","ながめせしまに"],at:1,m:"ウ",w:"詠嘆の終助詞「な」"},
 {k:["天つ風","雲の通ひ路","吹きとぢよ","をとめの姿","しばしとどめむ"],at:2,m:"ア",w:"「とぢよ」＝命令形"},
 {k:["わたの原","八十島かけて","漕ぎ出でぬと","人には告げよ","海人の釣舟"],at:3,m:"ア",w:"「告げよ」＝命令形"},
 {k:["ちはやぶる","神代も聞かず","竜田川","からくれなゐに","水くくるとは"],at:1,m:"ア",w:"「ず」＝終止形"},
 {k:["わびぬれば","今はた同じ","難波なる","みをつくしても","逢はむとぞ思ふ"],at:1,m:"ア",w:"「同じ」＝終止形"},
 {k:["月見れば","ちぢに物こそ","悲しけれ","わが身ひとつの","秋にはあらねど"],at:2,m:"イ",w:"「こそ」—「悲しけれ」（已然形）"},
 {k:["このたびは","幣も取りあへず","手向山","紅葉の錦","神のまにまに"],at:1,m:"ア",w:"「ず」＝終止形"},
 {k:["山里は","冬ぞさびしさ","まさりける","人目も草も","かれぬと思へば"],at:2,m:"イ",w:"「ぞ」—「ける」（連体形）"},
 {k:["心あてに","折らばや折らむ","初霜の","置きまどはせる","白菊の花"],at:1,m:"イ",w:"「や」—「折らむ」（連体形）"},
 {k:["誰をかも","知る人にせむ","高砂の","松も昔の","友ならなくに"],at:1,m:"イ",w:"「か」—「せむ」（連体形）"},
 {k:["人はいさ","心も知らず","ふるさとは","花ぞ昔の","香ににほひける"],at:1,m:"ア",w:"「ず」＝終止形"},
 {k:["忘らるる","身をば思はず","誓ひてし","人の命の","惜しくもあるかな"],at:1,m:"ア",w:"「ず」＝終止形"},
 {k:["しのぶれど","色に出でにけり","わが恋は","ものや思ふと","人の問ふまで"],at:1,m:"ア",w:"「けり」＝終止形"},
 {k:["恋すてふ","わが名はまだき","立ちにけり","人知れずこそ","思ひそめしか"],at:2,m:"ア",w:"「けり」＝終止形"},
 {k:["契りきな","かたみに袖を","しぼりつつ","末の松山","波越さじとは"],at:0,m:"ウ",w:"詠嘆の終助詞「な」"},
 {k:["大江山","いく野の道の","遠ければ","まだふみも見ず","天の橋立"],at:3,m:"ア",w:"「ず」＝終止形"},
 {k:["もろともに","あはれと思へ","山桜","花よりほかに","知る人もなし"],at:1,m:"ア",w:"「思へ」＝命令形"},
 {k:["高砂の","尾の上の桜","咲きにけり","外山の霞","立たずもあらなむ"],at:2,m:"ア",w:"「けり」＝終止形"}
];
const KUGIRE_NAME = ["初句切れ","二句切れ","三句切れ","四句切れ"];
const KUGIRE_WHY = [
 {m:"ア", t:"終止形・命令形"},
 {m:"イ", t:"係り結び"},
 {m:"ウ", t:"終助詞"}
];

/* 掛詞：p=和歌（傍線なし）、pairs=その歌に用いられた掛詞
   k=掛詞の語、x/y=掛けられた二つの意味（先頭が代表表記、以下は許容表記） */
const KAKE = [
 {p:"わが庵は都のたつみしかぞ住む世をうぢ山と人はいふなり",
  pairs:[{k:"うぢ", x:["宇治","宇治山"], y:["憂し","憂","憂き","うし","憂しと"]}]},
 {p:"花の色はうつりにけりないたづらにわが身世にふるながめせしまに",
  pairs:[{k:"ふる", x:["降る","降","降り"], y:["経る","経","古る"]},
         {k:"ながめ", x:["長雨"], y:["眺め","眺","眺むる"]}]},
 {p:"これやこの行くも帰るも別れては知るも知らぬもあふ坂の関",
  pairs:[{k:"あふ坂", x:["逢坂","逢坂の関","逢坂山"], y:["逢ふ","逢う","会ふ","会う","逢"]}]},
 {p:"みちのくのしのぶもぢずり誰ゆゑに乱れそめにしわれならなくに",
  pairs:[{k:"そめ", x:["染め","染","染む"], y:["初め","初","初む"]}]},
 {p:"立ち別れいなばの山の峰に生ふるまつとし聞かば今帰り来む",
  pairs:[{k:"いなば", x:["因幡","因幡の山","因幡山"], y:["往なば","去なば","往ぬ","去ぬ"]},
         {k:"まつ", x:["松"], y:["待つ","待"]}]},
 {p:"わびぬれば今はた同じ難波なるみをつくしても逢はむとぞ思ふ",
  pairs:[{k:"みをつくし", x:["澪標","澪つくし"], y:["身を尽くし","身を尽くす","身を尽くして"]}]},
 {p:"吹くからに秋の草木のしをるればむべ山風をあらしといふらむ",
  pairs:[{k:"あらし", x:["嵐"], y:["荒らし","荒し","荒らす"]}]},
 {p:"このたびは幣も取りあへず手向山紅葉の錦神のまにまに",
  pairs:[{k:"たび", x:["旅"], y:["度"]},
         {k:"手向山", x:["手向山","山の名","地名"], y:["手向く","手向","手向け","手向ける"]}]},
 {p:"名にし負はばあふ坂山のさねかづら人に知られでくるよしもがな",
  pairs:[{k:"あふ坂", x:["逢坂","逢坂山"], y:["逢ふ","逢う","会ふ","会う"]},
         {k:"くる", x:["来る","来"], y:["繰る","繰"]}]},
 {p:"みかの原わきて流るるいづみ川いつ見きとてか恋しかるらむ",
  pairs:[{k:"わきて", x:["湧きて","涌きて","湧く","湧き"], y:["分きて","別きて","分く","分き"]},
         {k:"いづみ", x:["泉川","泉","和泉"], y:["いつ見","何時見","いつ見き"],
          note:"「いづみ」と「いつ見」は同音の反復とみる立場もある。"}]},
 {p:"山里は冬ぞ寂しさまさりける人目も草もかれぬと思へば",
  pairs:[{k:"かれ", x:["枯れ","枯","枯る"], y:["離れ","離","離る","人離れ"]}]},
 {p:"かくとだにえやはいぶきのさしも草さしも知らじな燃ゆる思ひを",
  pairs:[{k:"いぶき", x:["伊吹","伊吹山"], y:["言ふ","言う","いふ","いう","息吹"]},
         {k:"思ひ", x:["思ひ","思い","思"], y:["火","ひ"]}]},
 {p:"大江山いく野の道の遠ければまだふみもみず天の橋立",
  pairs:[{k:"いく野", x:["生野"], y:["行く","行"]},
         {k:"ふみ", x:["文","手紙"], y:["踏み","踏む","踏"]}]},
 {p:"夜をこめて鳥のそら音ははかるともよにあふ坂の関はゆるさじ",
  pairs:[{k:"あふ坂", x:["逢坂","逢坂の関"], y:["逢ふ","逢う","会ふ","会う"]}]},
 {p:"春の夜の夢ばかりなる手枕にかひなく立たむ名こそ惜しけれ",
  pairs:[{k:"かひな", x:["甲斐なし","甲斐無し","甲斐なく","甲斐無く","かひなし","甲斐ない"], y:["腕"]}]}
];

/* 枕詞：p=和歌（【】が枕詞）、ans=導いている語、d=同じ歌からの誤答 */
const MAKURA = [
 {p:"【あしひきの】山鳥の尾のしだり尾のながながし夜をひとりかも寝む",ans:"山鳥",d:["しだり尾","ながながし夜","ひとり"],
  note:"枕詞「あしひきの」が本来導く語は「山」であるため、「山」も可とする。"},
 {p:"【ちはやぶる】神代も聞かず竜田川からくれなゐに水くくるとは",ans:"神代",d:["竜田川","からくれなゐ","水"]},
 {p:"【ひさかたの】光のどけき春の日にしづ心なく花の散るらむ",ans:"光",d:["春の日","しづ心","花"]}
];

/* 序詞：p=和歌（【】が序詞）、ans=導いている語、m=判断基準 */
const JO = [
 {p:"【あしひきの山鳥の尾のしだり尾の】ながながし夜をひとりかも寝む",ans:"ながながし",d:["山鳥","しだり尾","ひとり"],
  m:"ウ",w:"垂れ下がった山鳥の尾の長さを、長い夜にたとえている。"},
 {p:"立ち別れ【いなばの山の峰に生ふる】まつとし聞かば今帰り来む",ans:"まつ",d:["山","峰","帰り来む"],
  m:"イ",w:"「松」と「待つ」の掛詞で下句へつなぐ。",note:"「立ち別れ」から序詞に含める説もある。"},
 {p:"【住の江の岸による波】よるさへや夢の通ひ路人めよくらむ",ans:"よる",d:["波","夢の通ひ路","人め"],
  m:"ア",w:"波が「寄る」と「夜」の同じ音を重ねる。"},
 {p:"【難波潟みじかき蘆の】ふしの間も逢はでこの世を過ぐしてよとや",ans:"ふし",d:["蘆","世","逢はで"],
  m:"イ",w:"蘆の「節」と「臥し」の掛詞。",note:"節と節との間の短さで逢瀬の短さを表す比喩と見て「ウ」とする説もある。"},
 {p:"【みかの原わきて流るるいづみ川】いつ見きとてか恋しかるらむ",ans:"いつ見",d:["わきて","流るる","恋しかる"],
  m:"ア",w:"川の名「いづみ」の音を、下句の「いつ見」に重ねて導く。「いつ見」は一語で二つの意味を担う掛詞ではなく、同じ音を繰り返したもの。"},
 {p:"【浅茅生の小野の篠原】しのぶれどあまりてなどか人の恋しき",ans:"しのぶ",d:["小野","篠原","恋しき"],
  m:"ア",w:"「しの（篠）」と「しのぶ」の同じ音を重ねる。"}
];
const JO_WHY = [{m:"ア",t:"同音の反復"},{m:"イ",t:"掛詞"},{m:"ウ",t:"比喩"}];

/* 縁語：c=中心語、e=縁語、x=同じ歌の縁語でない語 */
const ENGO = [
 {p:"花の色はうつりにけりないたづらにわが身世にふるながめせしまに",c:"花",e:["うつり","ふる","ながめ"],x:["いたづら","わが身","世"]},
 {p:"これやこの行くも帰るも別れては知るも知らぬもあふ坂の関",c:"別れ",e:["行く","帰る","あふ坂"],x:["知る","知らぬ","関"]},
 {p:"筑波嶺の峰より落つるみなの川恋ぞ積もりて淵となりぬる",c:"みなの川",e:["峰","落つる","積もり","淵"],x:["筑波嶺","恋"]},
 {p:"みちのくのしのぶもぢずり誰ゆゑに乱れそめにしわれならなくに",c:"しのぶもぢずり",e:["乱れ","そめ"],x:["みちのく","誰ゆゑに","われ"]},
 {p:"難波潟短き蘆のふしの間も逢はでこの世を過ぐしてよとや",c:"蘆",e:["短き","ふし","世"],x:["難波潟","逢はで","過ぐして"]},
 {p:"みかの原わきて流るるいづみ川いつ見きとてか恋しかるらむ",c:"いづみ川",e:["わき","流るる"],x:["みかの原","いつ見","恋しかる"]},
 {p:"由良の門を渡る舟人かぢを絶え行方も知らぬ恋の道かな",c:"舟人",e:["門","渡る","かぢ","行方"],x:["由良","恋","道"]},
 {p:"風をいたみ岩打つ波のおのれのみ砕けてものを思ふころかな",c:"波",e:["風","岩","打つ","砕け"],x:["おのれ","もの思ふ","ころ"]},
 {p:"かくとだにえやはいぶきのさしも草さしも知らじな燃ゆる思ひを",c:"思ひ",e:["さしも草","燃ゆる"],x:["いぶき","知らじ","かくとだに"]},
 {p:"滝の音は絶えて久しくなりぬれど名こそ流れてなほ聞こえけれ",c:"滝",e:["音","絶え","流れ","聞こえ"],x:["久しく","名","なほ"]},
 {p:"めぐりあひて見しやそれとも分かぬ間に雲隠れにし夜半の月かな",c:"月",e:["めぐり","雲隠れ","夜半"],x:["見し","分かぬ","間"]},
 {p:"大江山いく野の道の遠ければまだふみもみず天の橋立",c:"道",e:["いく野","遠けれ","ふみ","橋立"],x:["大江山","天"]},
 {p:"いにしへの奈良の都の八重桜けふ九重ににほひぬるかな",c:"八重桜",e:["九重","にほひ"],x:["いにしへ","奈良の都","けふ"]},
 {p:"恨みわびほさぬ袖だにあるものを恋に朽ちなむ名こそ惜しけれ",c:"袖",e:["ほさぬ","朽ち"],x:["恨みわび","恋","名"]},
 {p:"春の夜の夢ばかりなる手枕にかひなく立たむ名こそ惜しけれ",c:"手枕",e:["夢","かひな"],x:["春の夜","立たむ名","惜し"]},
 {p:"音に聞く高師の浜のあだ波はかけじや袖の濡れもこそすれ",c:"あだ波",e:["浜","かけ","濡れ"],x:["音に聞く","高師","袖"]},
 {p:"憂かりける人を初瀬の山おろしよ激しかれとは祈らぬものを",c:"山おろし",e:["激しかれ"],x:["憂かりける","初瀬","祈らぬ"]},
 {p:"契りおきしさせもが露を命にてあはれ今年の秋もいぬめり",c:"露",e:["させも","命"],x:["契りおきし","あはれ","今年の秋"]}
];

/* 本歌取り */
const HONKA = [
 {p:"契りきなかたみに袖をしぼりつつ末の松山波越さじとは",ans:"本歌取り",d:["枕詞","序詞","縁語"],
  w:"本歌は「君をおきてあだし心をわが持たば末の松山波も越えなむ」（古今集・東歌）。"}
];

/* 分野の定義 */
const WAKA_SECTIONS = [
 {id:"kugire", name:"句切れ",   type:"kugire", data:KUGIRE, note:"切れ目をタップし、続けて根拠を選びます"},
 {id:"kake",   name:"掛詞",     type:"kake",   data:KAKE,   note:"掛詞の二つの意味を「○と○」の形で入力します"},
 {id:"makura", name:"枕詞",     type:"lead",   data:MAKURA, note:"枕詞が導いている語を選びます"},
 {id:"jo",     name:"序詞",     type:"jo",     data:JO,     note:"導いている語と、その判断基準を選びます"},
 {id:"engo",   name:"縁語",     type:"engo",   data:ENGO,   note:"中心語の縁語をすべて選びます"},
 {id:"honka",  name:"本歌取り", type:"tech",   data:HONKA,  note:"用いられている修辞技法を選びます"}
];

/* ==================== 百人一首 76〜100番の修辞法（分野を混ぜてランダム出題） ==================== */
/* 書式は「和歌の修辞法」と同じ。n＝歌番号 */
const W2_KUGIRE = [
 {n:80, k:["長からむ","心も知らず","黒髪の","乱れて今朝は","ものをこそ思へ"],at:1,m:"ア",w:"「ず」＝終止形"},
 {n:83, k:["世の中よ","道こそなけれ","思ひ入る","山の奥にも","鹿ぞ鳴くなる"],at:1,m:"イ",w:"「こそ」—「なけれ」（已然形）"},
 {n:84, k:["ながらへば","またこのごろや","しのばれむ","憂しと見し世ぞ","今は恋しき"],at:2,m:"イ",w:"「や」—「む」（連体形）"},
 {n:86, k:["嘆けとて","月やはものを","思はする","かこち顔なる","わが涙かな"],at:2,m:"イ",w:"「やは」—「する」（連体形）"},
 {n:89, k:["玉の緒よ","絶えなば絶えね","ながらへば","忍ぶることの","弱りもぞする"],at:1,m:"ア",w:"「ね」＝完了「ぬ」の命令形"},
 {n:90, k:["見せばやな","雄島のあまの","袖だにも","濡れにぞ濡れし","色は変はらず"],at:0,m:"ウ",w:"願望の終助詞「ばや」＋詠嘆の終助詞「な」"},
 {n:93, k:["世の中は","常にもがもな","渚漕ぐ","あまの小舟の","綱手かなしも"],at:1,m:"ウ",w:"願望の終助詞「もがも」＋詠嘆の終助詞「な」"},
 {n:95, k:["おほけなく","うき世の民に","おほふかな","わが立つ杣に","墨染の袖"],at:2,m:"ウ",w:"詠嘆の終助詞「かな」（下の句と倒置）"}
];
const W2_KAKE = [
 {n:88, p:"難波江の葦のかりねのひとよゆゑみをつくしてや恋ひわたるべき",
  pairs:[{k:"かりね", x:["刈り根","刈根","刈りね"], y:["仮寝","仮り寝","かり寝"]},
         {k:"ひとよ", x:["一節","一よ"], y:["一夜"]},
         {k:"みをつくし", x:["澪標","澪つくし"], y:["身を尽くし","身を尽くす","身を尽くして"]}]},
 {n:91, p:"きりぎりす鳴くや霜夜のさむしろに衣かたしきひとりかも寝む",
  pairs:[{k:"さむしろ", x:["寒し","寒"], y:["さ筵","狭筵","筵","むしろ","さむしろ"]}]},
 {n:96, p:"花さそふ嵐の庭の雪ならでふりゆくものはわが身なりけり",
  pairs:[{k:"ふりゆく", x:["降りゆく","降り行く","降る","降り"], y:["古りゆく","古り行く","古る","古り","経りゆく"]}]},
 {n:97, p:"来ぬ人をまつほの浦の夕なぎに焼くや藻塩の身もこがれつつ",
  pairs:[{k:"まつ", x:["松帆","松帆の浦","松"], y:["待つ","待"]}]},
 {n:100, p:"ももしきや古き軒端のしのぶにもなほあまりある昔なりけり",
  pairs:[{k:"しのぶ", x:["忍ぶ草","しのぶ草","忍草"], y:["偲ぶ","偲"]}]}
];
const W2_MAKURA = [
 {n:76, p:"わたの原漕ぎ出でて見れば【ひさかたの】雲居にまがふ沖つ白波",ans:"雲居",d:["わたの原","沖つ白波","見れば"]}
];
const W2_JO = [
 {n:77, p:"【瀬をはやみ岩にせかるる滝川の】われても末に逢はむとぞ思ふ",ans:"われ",d:["末","逢はむ","思ふ"],
  m:"ウ",w:"岩にせき止められて二つに分かれても、また一つに合わさる急流のさまを、別れても再び逢おうとする恋にたとえている。"},
 {n:97, p:"来ぬ人を【まつほの浦の夕なぎに焼くや藻塩の】身もこがれつつ",ans:"こがれ",d:["来ぬ人","夕なぎ","身"],
  m:"イ",w:"藻塩が火で「焦がれ」ることと、来ない人を「恋い焦がれる」ことの掛詞で下へつなぐ。",
  note:"「来ぬ人を」を除いた二句以降を序詞とする。比喩（ウ）とみる立場もある。"}
];
const W2_ENGO = [
 {n:80, p:"長からむ心も知らず黒髪の乱れて今朝はものをこそ思へ",c:"黒髪",e:["長から","乱れ"],x:["心","今朝","もの"]},
 {n:88, p:"難波江の葦のかりねのひとよゆゑみをつくしてや恋ひわたるべき",c:"難波江の葦",e:["かりね","ひとよ","みをつくし","わたる"],x:["恋ひ","ゆゑ"]},
 {n:89, p:"玉の緒よ絶えなば絶えねながらへば忍ぶることの弱りもぞする",c:"玉の緒",e:["絶え","ながらへ","弱り"],x:["忍ぶる","こと"]},
 {n:97, p:"来ぬ人をまつほの浦の夕なぎに焼くや藻塩の身もこがれつつ",c:"藻塩",e:["焼く","こがれ"],x:["来ぬ人","夕なぎ","身"]}
];
const W2_HONKA = [
 {n:90, p:"見せばやな雄島のあまの袖だにも濡れにぞ濡れし色は変はらず",ans:"本歌取り",d:["枕詞","序詞","体言止め"],
  w:"本歌は源重之「松島や雄島の磯にあさりせしあまの袖こそかくは濡れしか」（後拾遺集）。"},
 {n:91, p:"きりぎりす鳴くや霜夜のさむしろに衣かたしきひとりかも寝む",ans:"本歌取り",d:["枕詞","序詞","体言止め"],
  w:"本歌は「さむしろに衣かたしき今宵もや我を待つらむ宇治の橋姫」（古今集）。3番「あしひきの」の歌もふまえる。"},
 {n:94, p:"み吉野の山の秋風小夜更けてふるさと寒く衣うつなり",ans:"本歌取り",d:["枕詞","序詞","体言止め"],
  w:"本歌は坂上是則「み吉野の山の白雪つもるらしふるさと寒くなりまさるなり」（古今集）。"},
 {n:95, p:"おほけなくうき世の民におほふかなわが立つ杣に墨染の袖",ans:"本歌取り",d:["枕詞","序詞","縁語"],
  w:"本歌は伝教大師（最澄）「阿耨多羅三藐三菩提の仏たちわが立つ杣に冥加あらせたまへ」（新古今集）。"}
];
const W2_SECTIONS = [
 {id:"kugire", name:"句切れ",   type:"kugire", data:W2_KUGIRE},
 {id:"kake",   name:"掛詞",     type:"kake",   data:W2_KAKE},
 {id:"makura", name:"枕詞",     type:"lead",   data:W2_MAKURA},
 {id:"jo",     name:"序詞",     type:"jo",     data:W2_JO},
 {id:"engo",   name:"縁語",     type:"engo",   data:W2_ENGO},
 {id:"honka",  name:"本歌取り", type:"tech",   data:W2_HONKA}
];
const W2_ALL = [];
W2_SECTIONS.forEach(s => s.data.forEach(d => W2_ALL.push(wq(s,d))));
const W2_PTS = W2_SECTIONS.reduce((n,s) => n + wakaPts(s), 0);

/* ==================== 百人一首 上の句→下の句 ==================== */
/* n＝歌番号　a＝作者　k＝上の句　s＝下の句　y＝上の句の読み（現代仮名遣い・早押しの表示と決まり字の計算に使う）　h＝下の句の最初の仮名（歴史的仮名遣い） */
const KAMI = [
{n:1, a:"天智天皇", k:"秋の田の　かりほの庵の　苫をあらみ", s:"わが衣手は　露にぬれつつ", y:"あきのたの　かりほのいおの　とまをあらみ", h:"わ"},
{n:2, a:"持統天皇", k:"春過ぎて　夏来にけらし　白妙の", s:"衣ほすてふ　天の香具山", y:"はるすぎて　なつきにけらし　しろたえの", h:"こ"},
{n:3, a:"柿本人麻呂", k:"あしひきの　山鳥の尾の　しだり尾の", s:"ながながし夜を　ひとりかも寝む", y:"あしびきの　やまどりのおの　しだりおの", h:"な"},
{n:4, a:"山部赤人", k:"田子の浦に　うち出でてみれば　白妙の", s:"富士の高嶺に　雪は降りつつ", y:"たごのうらに　うちいでてみれば　しろたえの", h:"ふ"},
{n:5, a:"猿丸大夫", k:"奥山に　紅葉踏み分け　鳴く鹿の", s:"声聞く時ぞ　秋は悲しき", y:"おくやまに　もみじふみわけ　なくしかの", h:"こ"},
{n:6, a:"中納言家持", k:"かささぎの　渡せる橋に　置く霜の", s:"白きを見れば　夜ぞ更けにける", y:"かささぎの　わたせるはしに　おくしもの", h:"し"},
{n:7, a:"安倍仲麿", k:"天の原　ふりさけ見れば　春日なる", s:"三笠の山に　出でし月かも", y:"あまのはら　ふりさけみれば　かすがなる", h:"み"},
{n:8, a:"喜撰法師", k:"わが庵は　都のたつみ　しかぞ住む", s:"世をうぢ山と　人はいふなり", y:"わがいおは　みやこのたつみ　しかぞすむ", h:"よ"},
{n:9, a:"小野小町", k:"花の色は　うつりにけりな　いたづらに", s:"わが身世にふる　ながめせしまに", y:"はなのいろは　うつりにけりな　いたずらに", h:"わ"},
{n:10, a:"蝉丸", k:"これやこの　行くも帰るも　別れては", s:"知るも知らぬも　逢坂の関", y:"これやこの　ゆくもかえるも　わかれては", h:"し"},
{n:11, a:"参議篁", k:"わたの原　八十島かけて　漕ぎ出でぬと", s:"人には告げよ　海人の釣舟", y:"わたのはら　やそしまかけて　こぎいでぬと", h:"ひ"},
{n:12, a:"僧正遍昭", k:"天つ風　雲の通ひ路　吹きとぢよ", s:"をとめの姿　しばしとどめむ", y:"あまつかぜ　くものかよいじ　ふきとじよ", h:"を"},
{n:13, a:"陽成院", k:"筑波嶺の　峰より落つる　みなの川", s:"恋ぞつもりて　淵となりぬる", y:"つくばねの　みねよりおつる　みなのがわ", h:"こ"},
{n:14, a:"河原左大臣", k:"みちのくの　しのぶもぢずり　誰ゆゑに", s:"乱れそめにし　われならなくに", y:"みちのくの　しのぶもじずり　たれゆえに", h:"み"},
{n:15, a:"光孝天皇", k:"君がため　春の野に出でて　若菜摘む", s:"わが衣手に　雪は降りつつ", y:"きみがため　はるののにいでて　わかなつむ", h:"わ"},
{n:16, a:"中納言行平", k:"立ち別れ　いなばの山の　峰に生ふる", s:"まつとし聞かば　今帰り来む", y:"たちわかれ　いなばのやまの　みねにおうる", h:"ま"},
{n:17, a:"在原業平朝臣", k:"ちはやぶる　神代も聞かず　竜田川", s:"からくれなゐに　水くくるとは", y:"ちはやぶる　かみよもきかず　たつたがわ", h:"か"},
{n:18, a:"藤原敏行朝臣", k:"住の江の　岸に寄る波　よるさへや", s:"夢の通ひ路　人目よくらむ", y:"すみのえの　きしによるなみ　よるさえや", h:"ゆ"},
{n:19, a:"伊勢", k:"難波潟　短き蘆の　ふしの間も", s:"逢はでこの世を　過ぐしてよとや", y:"なにわがた　みじかきあしの　ふしのまも", h:"あ"},
{n:20, a:"元良親王", k:"わびぬれば　今はた同じ　難波なる", s:"みをつくしても　逢はむとぞ思ふ", y:"わびぬれば　いまはたおなじ　なにわなる", h:"み"},
{n:21, a:"素性法師", k:"今来むと　言ひしばかりに　長月の", s:"有明の月を　待ち出でつるかな", y:"いまこんと　いいしばかりに　ながつきの", h:"あ"},
{n:22, a:"文屋康秀", k:"吹くからに　秋の草木の　しをるれば", s:"むべ山風を　嵐といふらむ", y:"ふくからに　あきのくさきの　しおるれば", h:"む"},
{n:23, a:"大江千里", k:"月見れば　ちぢにものこそ　悲しけれ", s:"わが身ひとつの　秋にはあらねど", y:"つきみれば　ちぢにものこそ　かなしけれ", h:"わ"},
{n:24, a:"菅家", k:"このたびは　幣も取りあへず　手向山", s:"紅葉の錦　神のまにまに", y:"このたびは　ぬさもとりあえず　たむけやま", h:"も"},
{n:25, a:"三条右大臣", k:"名にし負はば　逢坂山の　さねかづら", s:"人に知られで　くるよしもがな", y:"なにしおわば　おうさかやまの　さねかずら", h:"ひ"},
{n:26, a:"貞信公", k:"小倉山　峰のもみぢ葉　心あらば", s:"今ひとたびの　みゆき待たなむ", y:"おぐらやま　みねのもみじば　こころあらば", h:"い"},
{n:27, a:"中納言兼輔", k:"みかの原　わきて流るる　いづみ川", s:"いつ見きとてか　恋しかるらむ", y:"みかのはら　わきてながるる　いずみがわ", h:"い"},
{n:28, a:"源宗于朝臣", k:"山里は　冬ぞ寂しさ　まさりける", s:"人目も草も　かれぬと思へば", y:"やまざとは　ふゆぞさびしさ　まさりける", h:"ひ"},
{n:29, a:"凡河内躬恒", k:"心あてに　折らばや折らむ　初霜の", s:"置きまどはせる　白菊の花", y:"こころあてに　おらばやおらん　はつしもの", h:"お"},
{n:30, a:"壬生忠岑", k:"有明の　つれなく見えし　別れより", s:"暁ばかり　憂きものはなし", y:"ありあけの　つれなくみえし　わかれより", h:"あ"},
{n:31, a:"坂上是則", k:"朝ぼらけ　有明の月と　見るまでに", s:"吉野の里に　降れる白雪", y:"あさぼらけ　ありあけのつきと　みるまでに", h:"よ"},
{n:32, a:"春道列樹", k:"山川に　風のかけたる　しがらみは", s:"流れもあへぬ　紅葉なりけり", y:"やまがわに　かぜのかけたる　しがらみは", h:"な"},
{n:33, a:"紀友則", k:"ひさかたの　光のどけき　春の日に", s:"しづ心なく　花の散るらむ", y:"ひさかたの　ひかりのどけき　はるのひに", h:"し"},
{n:34, a:"藤原興風", k:"誰をかも　知る人にせむ　高砂の", s:"松も昔の　友ならなくに", y:"たれをかも　しるひとにせん　たかさごの", h:"ま"},
{n:35, a:"紀貫之", k:"人はいさ　心も知らず　ふるさとは", s:"花ぞ昔の　香ににほひける", y:"ひとはいさ　こころもしらず　ふるさとは", h:"は"},
{n:36, a:"清原深養父", k:"夏の夜は　まだ宵ながら　明けぬるを", s:"雲のいづこに　月宿るらむ", y:"なつのよは　まだよいながら　あけぬるを", h:"く"},
{n:37, a:"文屋朝康", k:"白露に　風の吹きしく　秋の野は", s:"つらぬきとめぬ　玉ぞ散りける", y:"しらつゆに　かぜのふきしく　あきののは", h:"つ"},
{n:38, a:"右近", k:"忘らるる　身をば思はず　誓ひてし", s:"人の命の　惜しくもあるかな", y:"わすらるる　みをばおもわず　ちかいてし", h:"ひ"},
{n:39, a:"参議等", k:"浅茅生の　小野の篠原　しのぶれど", s:"あまりてなどか　人の恋しき", y:"あさじうの　おののしのはら　しのぶれど", h:"あ"},
{n:40, a:"平兼盛", k:"しのぶれど　色に出でにけり　わが恋は", s:"ものや思ふと　人の問ふまで", y:"しのぶれど　いろにいでにけり　わがこいは", h:"も"},
{n:41, a:"壬生忠見", k:"恋すてふ　わが名はまだき　立ちにけり", s:"人知れずこそ　思ひそめしか", y:"こいすちょう　わがなはまだき　たちにけり", h:"ひ"},
{n:42, a:"清原元輔", k:"契りきな　かたみに袖を　しぼりつつ", s:"末の松山　波越さじとは", y:"ちぎりきな　かたみにそでを　しぼりつつ", h:"す"},
{n:43, a:"権中納言敦忠", k:"逢ひ見ての　後の心に　くらぶれば", s:"昔はものを　思はざりけり", y:"あいみての　のちのこころに　くらぶれば", h:"む"},
{n:44, a:"中納言朝忠", k:"逢ふことの　絶えてしなくは　なかなかに", s:"人をも身をも　恨みざらまし", y:"おうことの　たえてしなくは　なかなかに", h:"ひ"},
{n:45, a:"謙徳公", k:"あはれとも　いふべき人は　思ほえで", s:"身のいたづらに　なりぬべきかな", y:"あわれとも　いうべきひとは　おもおえで", h:"み"},
{n:46, a:"曾禰好忠", k:"由良の門を　渡る舟人　かぢを絶え", s:"行方も知らぬ　恋の道かな", y:"ゆらのとを　わたるふなびと　かじをたえ", h:"ゆ"},
{n:47, a:"恵慶法師", k:"八重むぐら　しげれる宿の　さびしきに", s:"人こそ見えね　秋は来にけり", y:"やえむぐら　しげれるやどの　さびしきに", h:"ひ"},
{n:48, a:"源重之", k:"風をいたみ　岩打つ波の　おのれのみ", s:"砕けてものを　思ふころかな", y:"かぜをいたみ　いわうつなみの　おのれのみ", h:"く"},
{n:49, a:"大中臣能宣朝臣", k:"みかきもり　衛士のたく火の　夜は燃え", s:"昼は消えつつ　ものをこそ思へ", y:"みかきもり　えじのたくひの　よるはもえ", h:"ひ"},
{n:50, a:"藤原義孝", k:"君がため　惜しからざりし　命さへ", s:"長くもがなと　思ひけるかな", y:"きみがため　おしからざりし　いのちさえ", h:"な"},
{n:51, a:"藤原実方朝臣", k:"かくとだに　えやはいぶきの　さしも草", s:"さしも知らじな　燃ゆる思ひを", y:"かくとだに　えやはいぶきの　さしもぐさ", h:"さ"},
{n:52, a:"藤原道信朝臣", k:"明けぬれば　暮るるものとは　知りながら", s:"なほ恨めしき　朝ぼらけかな", y:"あけぬれば　くるるものとは　しりながら", h:"な"},
{n:53, a:"右大将道綱母", k:"嘆きつつ　ひとり寝る夜の　明くる間は", s:"いかに久しき　ものとかは知る", y:"なげきつつ　ひとりぬるよの　あくるまは", h:"い"},
{n:54, a:"儀同三司母", k:"忘れじの　行く末までは　かたければ", s:"今日を限りの　命ともがな", y:"わすれじの　ゆくすえまでは　かたければ", h:"け"},
{n:55, a:"大納言公任", k:"滝の音は　絶えて久しく　なりぬれど", s:"名こそ流れて　なほ聞こえけれ", y:"たきのおとは　たえてひさしく　なりぬれど", h:"な"},
{n:56, a:"和泉式部", k:"あらざらむ　この世のほかの　思ひ出に", s:"いまひとたびの　逢ふこともがな", y:"あらざらん　このよのほかの　おもいでに", h:"い"},
{n:57, a:"紫式部", k:"めぐり逢ひて　見しやそれとも　わかぬ間に", s:"雲隠れにし　夜半の月かな", y:"めぐりあいて　みしやそれとも　わかぬまに", h:"く"},
{n:58, a:"大弐三位", k:"有馬山　猪名の笹原　風吹けば", s:"いでそよ人を　忘れやはする", y:"ありまやま　いなのささはら　かぜふけば", h:"い"},
{n:59, a:"赤染衛門", k:"やすらはで　寝なましものを　小夜更けて", s:"かたぶくまでの　月を見しかな", y:"やすらわで　ねなましものを　さよふけて", h:"か"},
{n:60, a:"小式部内侍", k:"大江山　いく野の道の　遠ければ", s:"まだふみもみず　天の橋立", y:"おおえやま　いくののみちの　とおければ", h:"ま"},
{n:61, a:"伊勢大輔", k:"いにしへの　奈良の都の　八重桜", s:"けふ九重に　にほひぬるかな", y:"いにしえの　ならのみやこの　やえざくら", h:"け"},
{n:62, a:"清少納言", k:"夜をこめて　鳥のそら音は　はかるとも", s:"よに逢坂の　関はゆるさじ", y:"よをこめて　とりのそらねは　はかるとも", h:"よ"},
{n:63, a:"左京大夫道雅", k:"今はただ　思ひ絶えなむ　とばかりを", s:"人づてならで　言ふよしもがな", y:"いまはただ　おもいたえなん　とばかりを", h:"ひ"},
{n:64, a:"権中納言定頼", k:"朝ぼらけ　宇治の川霧　たえだえに", s:"あらはれわたる　瀬々の網代木", y:"あさぼらけ　うじのかわぎり　たえだえに", h:"あ"},
{n:65, a:"相模", k:"恨みわび　ほさぬ袖だに　あるものを", s:"恋に朽ちなむ　名こそ惜しけれ", y:"うらみわび　ほさぬそでだに　あるものを", h:"こ"},
{n:66, a:"前大僧正行尊", k:"もろともに　あはれと思へ　山桜", s:"花よりほかに　知る人もなし", y:"もろともに　あわれとおもえ　やまざくら", h:"は"},
{n:67, a:"周防内侍", k:"春の夜の　夢ばかりなる　手枕に", s:"かひなく立たむ　名こそ惜しけれ", y:"はるのよの　ゆめばかりなる　たまくらに", h:"か"},
{n:68, a:"三条院", k:"心にも　あらでうき世に　ながらへば", s:"恋しかるべき　夜半の月かな", y:"こころにも　あらでうきよに　ながらえば", h:"こ"},
{n:69, a:"能因法師", k:"嵐吹く　三室の山の　もみぢ葉は", s:"竜田の川の　錦なりけり", y:"あらしふく　みむろのやまの　もみじばは", h:"た"},
{n:70, a:"良暹法師", k:"さびしさに　宿を立ち出でて　ながむれば", s:"いづこも同じ　秋の夕暮れ", y:"さびしさに　やどをたちいでて　ながむれば", h:"い"},
{n:71, a:"大納言経信", k:"夕されば　門田の稲葉　おとづれて", s:"葦のまろやに　秋風ぞ吹く", y:"ゆうされば　かどたのいなば　おとずれて", h:"あ"},
{n:72, a:"祐子内親王家紀伊", k:"音に聞く　高師の浜の　あだ波は", s:"かけじや袖の　濡れもこそすれ", y:"おとにきく　たかしのはまの　あだなみは", h:"か"},
{n:73, a:"権中納言匡房", k:"高砂の　尾の上の桜　咲きにけり", s:"外山の霞　立たずもあらなむ", y:"たかさごの　おのえのさくら　さきにけり", h:"と"},
{n:74, a:"源俊頼朝臣", k:"憂かりける　人を初瀬の　山おろしよ", s:"はげしかれとは　祈らぬものを", y:"うかりける　ひとをはつせの　やまおろしよ", h:"は"},
{n:75, a:"藤原基俊", k:"契りおきし　させもが露を　命にて", s:"あはれ今年の　秋もいぬめり", y:"ちぎりおきし　させもがつゆを　いのちにて", h:"あ"},
{n:76, a:"法性寺入道前関白太政大臣", k:"わたの原　漕ぎ出でて見れば　ひさかたの", s:"雲居にまがふ　沖つ白波", y:"わたのはら　こぎいでてみれば　ひさかたの", h:"く"},
{n:77, a:"崇徳院", k:"瀬をはやみ　岩にせかるる　滝川の", s:"われても末に　逢はむとぞ思ふ", y:"せをはやみ　いわにせかるる　たきがわの", h:"わ"},
{n:78, a:"源兼昌", k:"淡路島　かよふ千鳥の　鳴く声に", s:"幾夜寝覚めぬ　須磨の関守", y:"あわじしま　かようちどりの　なくこえに", h:"い"},
{n:79, a:"左京大夫顕輔", k:"秋風に　たなびく雲の　絶え間より", s:"もれ出づる月の　影のさやけさ", y:"あきかぜに　たなびくくもの　たえまより", h:"も"},
{n:80, a:"待賢門院堀河", k:"長からむ　心も知らず　黒髪の", s:"乱れて今朝は　ものをこそ思へ", y:"ながからん　こころもしらず　くろかみの", h:"み"},
{n:81, a:"後徳大寺左大臣", k:"ほととぎす　鳴きつる方を　ながむれば", s:"ただ有明の　月ぞ残れる", y:"ほととぎす　なきつるかたを　ながむれば", h:"た"},
{n:82, a:"道因法師", k:"思ひわび　さても命は　あるものを", s:"憂きに堪へぬは　涙なりけり", y:"おもいわび　さてもいのちは　あるものを", h:"う"},
{n:83, a:"皇太后宮大夫俊成", k:"世の中よ　道こそなけれ　思ひ入る", s:"山の奥にも　鹿ぞ鳴くなる", y:"よのなかよ　みちこそなけれ　おもいいる", h:"や"},
{n:84, a:"藤原清輔朝臣", k:"ながらへば　またこのごろや　しのばれむ", s:"憂しと見し世ぞ　今は恋しき", y:"ながらえば　またこのごろや　しのばれん", h:"う"},
{n:85, a:"俊恵法師", k:"夜もすがら　もの思ふころは　明けやらで", s:"閨のひまさへ　つれなかりけり", y:"よもすがら　ものおもうころは　あけやらで", h:"ね"},
{n:86, a:"西行法師", k:"嘆けとて　月やはものを　思はする", s:"かこち顔なる　わが涙かな", y:"なげけとて　つきやはものを　おもわする", h:"か"},
{n:87, a:"寂蓮法師", k:"村雨の　露もまだひぬ　槙の葉に", s:"霧立ちのぼる　秋の夕暮れ", y:"むらさめの　つゆもまだひぬ　まきのはに", h:"き"},
{n:88, a:"皇嘉門院別当", k:"難波江の　葦のかりねの　ひとよゆゑ", s:"みをつくしてや　恋ひわたるべき", y:"なにわえの　あしのかりねの　ひとよゆえ", h:"み"},
{n:89, a:"式子内親王", k:"玉の緒よ　絶えなば絶えね　ながらへば", s:"忍ぶることの　弱りもぞする", y:"たまのおよ　たえなばたえね　ながらえば", h:"し"},
{n:90, a:"殷富門院大輔", k:"見せばやな　雄島のあまの　袖だにも", s:"濡れにぞ濡れし　色は変はらず", y:"みせばやな　おじまのあまの　そでだにも", h:"ぬ"},
{n:91, a:"後京極摂政前太政大臣", k:"きりぎりす　鳴くや霜夜の　さむしろに", s:"衣かたしき　ひとりかも寝む", y:"きりぎりす　なくやしもよの　さむしろに", h:"こ"},
{n:92, a:"二条院讃岐", k:"わが袖は　潮干に見えぬ　沖の石の", s:"人こそ知らね　乾く間もなし", y:"わがそでは　しおひにみえぬ　おきのいしの", h:"ひ"},
{n:93, a:"鎌倉右大臣", k:"世の中は　常にもがもな　渚漕ぐ", s:"あまの小舟の　綱手かなしも", y:"よのなかは　つねにもがもな　なぎさこぐ", h:"あ"},
{n:94, a:"参議雅経", k:"み吉野の　山の秋風　小夜更けて", s:"ふるさと寒く　衣打つなり", y:"みよしのの　やまのあきかぜ　さよふけて", h:"ふ"},
{n:95, a:"前大僧正慈円", k:"おほけなく　うき世の民に　おほふかな", s:"わが立つ杣に　墨染の袖", y:"おおけなく　うきよのたみに　おおうかな", h:"わ"},
{n:96, a:"入道前太政大臣", k:"花さそふ　嵐の庭の　雪ならで", s:"ふりゆくものは　わが身なりけり", y:"はなさそう　あらしのにわの　ゆきならで", h:"ふ"},
{n:97, a:"権中納言定家", k:"来ぬ人を　まつほの浦の　夕なぎに", s:"焼くや藻塩の　身もこがれつつ", y:"こぬひとを　まつほのうらの　ゆうなぎに", h:"や"},
{n:98, a:"従二位家隆", k:"風そよぐ　ならの小川の　夕暮れは", s:"みそぎぞ夏の　しるしなりける", y:"かぜそよぐ　ならのおがわの　ゆうぐれは", h:"み"},
{n:99, a:"後鳥羽院", k:"人もをし　人も恨めし　あぢきなく", s:"世を思ふゆゑに　もの思ふ身は", y:"ひともおし　ひともうらめし　あじきなく", h:"よ"},
{n:100, a:"順徳院", k:"ももしきや　古き軒端の　しのぶにも", s:"なほあまりある　昔なりけり", y:"ももしきや　ふるきのきばの　しのぶにも", h:"な"}
];

/* ==================== 助動詞 ==================== */
/* 助動詞：高校古文ブラッシュアップセミナー「助動詞の核心」より
   no＝大問番号（同じ本文の小問は 7-1 のように枝番）　【】＝傍線部　〈 〉＝記号　\n＝改行 */
const JD = [
{g:"る・らる", items:[
 {no:"1", src:"近畿大", c:"◎", body:"明日見れば、大蟹八つ集まり、その蛇篠然（しょうぜん）にむしり段（つた）切ら【る】。",
  q:"傍線部と文法的に同じものはどれか。最も適切なものを選べ。",
  opts:["冬はいかなる所にも住ま【る】","いかさまにかと思しまどは【る】","交野の少将には笑は【れ】給ひけむかし","今日はまして母の悲しがら【るる】事は"],
  a:3, why:"蛇が蟹に切られる受身。3は「少将に」の「に」があり受身。1可能、2・4自発。"},
 {no:"2", src:"明治大", c:"◎", body:"されば、師つねに「…」と諭さ【れ】たり。",
  q:"傍線部「れ」と同じ意味のものを一つ選べ。",
  opts:["筆をとれば物書か【れ】楽器をとれば音を立てんと思ふ","飢ゑを助け嵐を防ぐよすがなくてはあら【れ】ぬわざなれば","むさぼる心に引か【れ】てみづから身を恥づかしむるを","大臣の寝殿に鳶ゐさせじとて縄を張ら【れ】たりけるを"],
  a:4, why:"主語「師」が偉い人で尊敬。4も大臣が主語の尊敬。1自発、2可能（打消を伴う）、3受身。"},
 {no:"3", src:"専修大", c:"◎", body:"…恐ろしげなること命限りつと思ひ惑は【る】。",
  q:"傍線部に用いられた助動詞「る」と同じ用法の「る」を選べ。",
  opts:["故宮のはてまでそしら【れ】させ給ひしもこれによりてぞかし。","かくてもあら【れ】けるよとあはれに見るほどに","今日は都のみぞ思ひやら【るる】","堀川殿にて舎人が寝たる足を狐に食は【る】","かりそめに言ひ散らさ【れ】しあだなるたはぶれ言も"],
  a:3, why:"心情語「思ひ惑ふ」に付く自発。3「思ひやる」も自発。1・4受身、2可能。"},
 {no:"4", src:"大分大", conv:true, c:"◎", body:"世にはやるといふ事どもを見聞くに、道々しきにも、芸能にも、よきことのみおこなは【るる】にはあらで、おほかたがなしやすく、まなびやすき事の、まづはやるなりけり。",
  q:"傍線部の助動詞の意味として最も適当なものを選べ。",
  opts:["受身","尊敬","自発","可能"],
  a:1, why:"「よいことばかりが（世に）行われる」の受身。"},
 {no:"5", src:"駒沢大", c:"◎", body:"「…そもそもさまでやはなほ憂くて命あらむ」など。心細うて言は【る】。\n袖ひつる時をだにこそ嘆きしか身さへ時雨のふりもゆくかな（蜻蛉日記）",
  q:"傍線部「言はる」とはどういう意味か。最も適当なものを選べ。",
  opts:["ア　言い張る","イ　おっしゃる","ウ　人に言われる","エ　願いをかける","オ　自然と口に出る"],
  a:5, why:"「心細う」という心情を受けて、思わず口をついて出る自発。"},
 {no:"6", src:"日本大", c:"◎", body:"見し東路のことなども思ひ出で【られ】て",
  q:"傍線部と文法上同一なものはどれか。最も適当なものを選べ。",
  opts:["なきことによりてかく罪せ【られ】給ふを","馬引き返して逃げ【られ】にけり","大臣の宣はく、「それはいかで見【られ】しぞ」","笑ひもせ【られ】「あはれ」とも独りごたるるに"],
  a:4, why:"「思ひ出づ」に付く自発。4も自然と笑いが出る自発。1受身。2は主語が明示されていないが尊敬。3も尊敬。"},
 {no:"7-1", src:"学習院大", c:"◎", body:"〈A〉死にて閻魔の庁に召さ【れ】て、王の御前とおぼしき所に参りたるに、\n〈B〉「この玉の簾のうちにゐさせ給ひて、かやうに物の沙汰して、我をかへさ【るる】人は…」",
  q:"傍線部Aの助動詞の意味を選べ。",
  opts:["自発","尊敬","可能","受身","存続","完了"],
  a:4, why:"閻魔王に召される受身。"},
 {no:"7-2", src:"学習院大", c:"◎", body:"〈A〉死にて閻魔の庁に召さ【れ】て、王の御前とおぼしき所に参りたるに、\n〈B〉「この玉の簾のうちにゐさせ給ひて、かやうに物の沙汰して、我をかへさ【るる】人は…」",
  q:"傍線部Bの助動詞の意味を選べ。",
  opts:["自発","尊敬","可能","受身","存続","完了"],
  a:2, why:"閻魔王への敬意。直前の「ゐさせ給ひて」と同じ人物を主語とする尊敬。"},
 {no:"8", src:"中央大", c:"◎", body:"八月になりて、二十余日の暁がたの月、いみじくあはれに、山の方はこぐらく、縄の音も似るものなくのみながめ【られ】て、（更級日記）",
  q:"傍線部「られ」と同じ意味で用いられているものを選べ。",
  opts:["A　さて、殿にかうなむ、仰せ【られ】し","B　入り給ひてふし給へれど、寝もね【られ】ず","C　問いつめ【られ】て、え答へずなりはべりつ","D　女はその後ものおぼえで、嘆きのみせ【らるれ】"],
  a:4, why:"「ながむ（物思いにふける）」に付く自発。Dの「嘆く」も心情で自発。A尊敬、B可能（打消）、C受身。"},
 {no:"9", src:"明治大", c:"◎", body:"夢に夢みる心ちして、我が身にもあら【れ】侍らぬままに、てづからもとどり切りて、横竹といふ所におはして、行ひすましていまそかりけり。（撰集抄）",
  q:"傍線部「れ」の文法的意味として最も適当なものを選べ。",
  opts:["受身","可能","完了","自発","尊敬"],
  a:2, why:"打消「ぬ」を伴う可能。"}
]},
{g:"す・さす・しむ", items:[
 {no:"10", src:"白百合女子大", conv:true, c:"◎", body:"見るに打た【せ】むことのいとほしうおぼえければ、",
  q:"傍線部の文法的説明として最も適当なものを選べ。",
  opts:["使役の助動詞「す」の未然形","尊敬の助動詞「す」の未然形","使役の助動詞「す」の連用形","尊敬の助動詞「す」の連用形"],
  a:1, why:"下に尊敬語がなく使役。「む」に続くので未然形。"},
 {no:"11", src:"神奈川大", c:"◎", body:"しばしあれば、宮、紅の御衣二つばかりにおしつつまれて、鞠のごとく御簾中よりころび出で【させ】給ひて、",
  q:"傍線部の文法的説明として最適なものを選べ。",
  opts:["「させ」は尊敬の助動詞","「させ」は使役の助動詞","「さ」は動詞の一部、「せ」は尊敬の助動詞","「さ」は動詞の一部、「せ」は使役の助動詞"],
  a:1, why:"下二段「出づ」の未然形「出で」＋「させ」。主語は宮、下に「給ふ」で尊敬。"},
 {no:"12", src:"多摩川大", conv:true, c:"◎", body:"今は昔、田舎の児の比叡の山へ登りたりけるが、桜のめでたく咲きたりけるに、風のはげしく吹きけるを見て、この児さめざめと泣きけるを見て、僧のやはら寄りて、「などかうは泣かさせ給ふぞ。この花の散るを惜しう覚えさせ給ふか。」",
  q:"本文には文法上の誤りが一か所ある。それを含むものを選べ。",
  opts:["登りたりける","泣かさせ給ふ","惜しう","覚えさせ給ふ"],
  a:2, why:"正しくは「泣かせ給ふ」。四段「泣く」の未然形（ア段）には「す」が付く。「覚え」は下二段なので「させ」で正しい。"},
 {no:"13", src:"同志社大", c:"◎", body:"この道に志の深かりし事は、道因入道並びなき者なり。七、八十になるまで、秀歌詠ま【せ】給へと祈らむため、かちより住吉へ月詣でしたる、いとありがたきことなり。",
  q:"傍線部「せ」と同じ意味・用法のものを選べ。",
  opts:["上おはしますに、御覧じていみじう驚か【せ】給ふ。","こなたかなたに心をあはせて、はしたなめわづらは【せ】給ふ。","父判官も軍奉行をつかまつら【せ】らるる上は、われこそ先陣を駆けめ。","家来多く討た【せ】、馬の腹射させて引き退く。","御門おりさ【せ】給ひて、春宮四つにならせ給ふにゆづり申させ給ふ。"],
  a:2, why:"本文は住吉の神に「（私に）秀歌を詠ませてください」と祈る使役で、「給ふ」を伴いながら使役である点が要。2も女御たちが更衣を困らせる使役で「給ふ」を伴う。1は帝を主語とする尊敬（せ給ふ＝二重尊敬）。3は父判官を主語とし、下に尊敬「らるる」を伴う尊敬（せらるる）。4は尊敬語を伴わない使役で、軍記物特有の「討たれる」の意。5は「させ」が尊敬の助動詞で「せ」はその一部（させ給ふ＝二重尊敬）。"}
]},
{g:"ず", items:[
 {no:"14-1", src:"学習院大", conv:true, c:"◎", body:"亭主腹立して、客を露地に入れてから、提灯をともして迎ひに出るに、客はまだ合点ゆか【ず】〈①〉、夜の足もとするこそをかしけれ。あるじおもしろから【ね】〈②〉ば、花入れに土つきたる芋の葉をいけて見すれども、そのとほりなり。とかく心得【ぬ】〈③〉人には心得あるべし。",
  q:"傍線部①の助動詞「ず」の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形"],
  a:2, why:"読点で文を中止しているので連用形（中止法）。"},
 {no:"14-2", src:"学習院大", conv:true, c:"◎", body:"亭主腹立して、客を露地に入れてから、提灯をともして迎ひに出るに、客はまだ合点ゆか【ず】〈①〉、夜の足もとするこそをかしけれ。あるじおもしろから【ね】〈②〉ば、花入れに土つきたる芋の葉をいけて見すれども、そのとほりなり。とかく心得【ぬ】〈③〉人には心得あるべし。",
  q:"傍線部②の助動詞「ず」の活用形を選べ。",
  opts:["未然形","連用形","連体形","已然形"],
  a:4, why:"「ね＋ば」で已然形（確定条件）。"},
 {no:"14-3", src:"学習院大", conv:true, c:"◎", body:"亭主腹立して、客を露地に入れてから、提灯をともして迎ひに出るに、客はまだ合点ゆか【ず】〈①〉、夜の足もとするこそをかしけれ。あるじおもしろから【ね】〈②〉ば、花入れに土つきたる芋の葉をいけて見すれども、そのとほりなり。とかく心得【ぬ】〈③〉人には心得あるべし。",
  q:"傍線部③の助動詞「ず」の活用形を選べ。",
  opts:["終止形","連体形","已然形","命令形"],
  a:2, why:"体言「人」に続く連体形。"},
 {no:"15", src:"早稲田大", c:"◎", multi:true, body:"げに、かやうの筋にてこそ人の諫めをも、みづからの心にも従は【ぬ】やうにはべりけれ。",
  q:"傍線部の助動詞「ぬ」と異なる助動詞を四つ選べ。",
  opts:["みな人は、まことの道に入り【ぬ】なり。","わびしさの千種の数も忘られ【ぬ】べし。","おいらかに、あたりよりだに、な歩きそとやは宣は【ぬ】。","この国に見え【ぬ】玉の枝なり。","翁を、いとほしくかなしと思しつる事も失せ【ぬ】。","泣き【ぬ】ばかりに、恨みののしること限りなし。"],
  a:[1,2,5,6], why:"本文は打消「ず」の連体形。1・2・5・6は連用形接続の完了「ぬ」。3は「やは」の結び、4は体言に続き、いずれも打消の連体形。"}
]},
{g:"む・むず", items:[
 {no:"16", src:"同志社大", c:"◎", body:"文を多くみれば、おのづからひとり知らるべき事なり。始めより一枚二枚の文にても、のこらず見解せ【む】とする事なりがたかるべし。功をつもればおのづからことわり分明なりと申されけるとなり。",
  q:"傍線部の「む」と同じ意味のものを選べ。",
  opts:["折にふれば、なにかはあはれならざら【む】。","いとやすきこと、たしかに守り侍ら【む】。","子といふもの、なくてありな【む】。","この獅子の立ちやう、いとめづらし。深きゆゑあら【む】。","思は【む】子を法師になしたらむこそ心ぐるしけれ。"],
  a:2, why:"「むとす」で「〜しようとする」の意志。2は一人称の意志。1推量（反語）、3適当、4推量、5婉曲。"},
 {no:"17-1", src:"同志社大", c:"◎", body:"四条大納言、…大納言辞退し申さ【む】〈ア〉とせられけるに、匡衡を招きて、「辞表を奉らむと思ふあひだ、…貴殿ばかりぞ書きひらかれ【む】〈イ〉と思ふ」といはれければ、…",
  q:"傍線部アの「む」と同じ文法的意味のものを選べ。",
  opts:["少納言よ、香炉峰の雪、いかなら【む】。","思は【む】子を法師になしたらむこそ心ぐるしけれ。","熟田津に船乗りせ【む】と月待てば潮もかなひぬ今はこぎ出でな。","吾と思は【む】人々は高綱に組めや。","今さらになにかはおほとのごもる。起きさせ給は【む】。"],
  a:3, why:"「むとす」で意志。3も「船出しよう」の意志。"},
 {no:"17-2", src:"同志社大", c:"◎", body:"四条大納言、…大納言辞退し申さ【む】〈ア〉とせられけるに、匡衡を招きて、「辞表を奉らむと思ふあひだ、…貴殿ばかりぞ書きひらかれ【む】〈イ〉と思ふ」といはれければ、…",
  q:"傍線部イの「む」と同じ文法的意味のものを選べ。",
  opts:["少納言よ、香炉峰の雪、いかなら【む】。","思は【む】子を法師になしたらむこそ心ぐるしけれ。","熟田津に船乗りせ【む】と月待てば潮もかなひぬ今はこぎ出でな。","吾と思は【む】人々は高綱に組めや。","今さらになにかはおほとのごもる。起きさせ給は【む】。"],
  a:1, why:"「辞表をうまくお書きになれるのはあなただけだろう」という推量。主語が二人称なら適当・勧誘というのはあくまで目安で、文意から判断する。"},
 {no:"18", src:"神奈川大", c:"◎", body:"「さて鷹飼はでは、いかがしたまは【むずる】」といひたれば、やをらたちはしりて、しすゑたる鷹を、にぎりはなちつ。",
  q:"傍線部の解釈として最適のものを選べ。",
  opts:["どのようになさるおつもりか。","どのようにするつもりか。","どのようにもなされないだろう。","どのようになされてもいいだろう。"],
  a:1, why:"「たまふ」があり相手の動作。相手の意志を問う。"},
 {no:"19", src:"センター試験", c:"◎", body:"・軒端の梅の、かつ咲きそめたるを、女の童折りて、「君ならでは」と見せたりしかば、顔近く引き寄せ、「うれしげにも咲きたる花かな。色よりも香こそあはれなれ。我はかく、今日明日とおぼゆるを、げにこの世のほかの思ひ出これなら【ん】〈a〉かし。桜はまだしくて見ざらんぞ口惜しき。」など、思ひ入れたる顔のにほひ、あらぬ人なれど、さすがになつかしからずはあらず。\n・翁と母、手を捕らへて、呼び生け呼び生け、「なほ言はまほしから【ん】〈b〉ことあらば、のたまへ。心のうち晴るけやらぬは罪深し」など言へば、うちうなづき、「我をば煙となし給ふな。それなん心にかかる。先立ちて二人の親に嘆かせたてまつらん心憂さ、黄泉路もやすくは行きやられじ。また病ひ少し緩みある折々は、辞世の歌、心にかけしを詠みおかず成りぬると、姉君のただならずおはして、近きほどに生ませ給へらん稚児の、めづらかにをかしからん顔つき見ずなりなん、いとど残り多かる。さならでは何の思ひおくことあらん。かまへて亡骸を損なはでをさめて【ん】〈c〉。もしたがひもぞする」とうしろめたげなり。\n・四、五日ありて、初桜の面白きを人のもとよりおこせたるに、とく、ゆかしがりつるものを見せ【ん】〈d〉と、花瓶に挿しおきたれば、うちながめて、「はや咲きにけり。春のゆくへも知らぬ間に」と、言の葉ごとに偲ばるべきふしをとどめ、はかなき筆のすさみにも、あはれなることをのみ書きおけるは、長き世の形見にも見よとなるべし。",
  q:"傍線部a〜dの「ん」の文法的意味の組み合わせとして正しいものを選べ。",
  opts:["a婉曲　b推量　c勧誘　d意志","a推量　b婉曲　c勧誘　d意志","a推量　b意志　c婉曲　d勧誘","a意志　b婉曲　c勧誘　d推量","a婉曲　b推量　c意志　d勧誘"],
  a:2, why:"a文末「かし」を伴う推量、b下に体言「こと」で婉曲、c臨終の者が家族に頼む勧誘、d自分が見せようとする意志。"}
]},
{g:"じ", items:[
 {no:"20", src:"中央大", c:"◎", body:"祭りのころはなべて今めかしう見ゆるにやあらむ、あやしき小家の半蔀も、葵などかざして、心地よげなる、童べの、柏・袴清げに着て、さまざまの物忌みども付け、化粧して、我も劣ら【　】といどみたる気色どもにて行きちがふは、をかしく見ゆるを…",
  q:"空欄に入れるのにもっとも適当なものを選べ。",
  opts:["A　まし","B　まじ","C　じ","D　め","E　ぬ"],
  a:3, why:"一人称の打消意志「劣るまい」。未然形「劣ら」に付くのは「じ」（「まじ」は終止形接続）。"}
]},
{g:"まし", items:[
 {no:"21", src:"関西学院大", c:"◎", body:"この君達のおはせざらましかば、今宵のねぶりさましは【　】。",
  q:"文中の空白部を補うのに最も適当な語を選べ。",
  opts:["ア　なかるべし","イ　なかるまじ","ウ　なかりけむ","エ　なからまし","オ　なかるらむ"],
  a:4, why:"「ましかば〜まし」の反実仮想。"},
 {no:"22", src:"神戸女学院大", c:"◎", body:"もろともに錦を着てやかへら【まし】うきにたへたる心なりせば",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["希望","反実仮想","尊敬","受身","使役","比況"],
  a:2, why:"「せば〜まし」の反実仮想。"},
 {no:"23", src:"関西学院大", c:"◎", body:"「絶えぬ、と見【　】ば、かりに来るにはまさりなまし」など思ひ続くる折に、ものしたる日あり。",
  q:"次の空欄に入る助動詞を選べ。",
  opts:["ざれ","ぬれ","らめ","ましか","まほしけれ"],
  a:4, why:"「ましかば〜まし」の反実仮想。"},
 {no:"24", src:"早稲田大", c:"◎", body:"つれなき世のあはれさもみづから聞え合せたくなどあれば、例のうち、寝るほどの鐘の響きに、人知れず頼みをかくるも、思へばあさましく、世の常ならずあだなる身の行方、つひにいかに果てんとすらんと、心細く思ひつづくるにも、ありしながらの心ならましかば、浮きたる身のとがもかうまでは思ひ知らずぞ過ぎ【まし】。",
  q:"傍線部「まし」は、文法上、上の語句のどれに呼応しているか選べ。",
  opts:["イ　つひに","ロ　いかに","ハ　心細く","ニ　ましかば","ホ　かうまでは"],
  a:4, why:"「ましかば〜まし」の呼応。"},
 {no:"25", src:"北海道大", conv:true, c:"◎", body:"（光源氏は晩春のある日、北山で可憐な紫の君を垣間見て、ぜひ自宅に引きとりたいと希望していた。だが、祖母尼上は紫の君の幼なさを理由に固辞している。）\n尼上「いとかたじけなきわざにもはべるかな。この君だに、かしこまりも聞こえたまひつべきほどなら【ましかば】」とのたまふ。あはれに聞きたまひて、「何か浅う思ひたまへむことゆゑ、かうすきずきしきさまを見えたてまつらむ。」",
  q:"傍線部は「〜ましかば」と言いさした形で終わっている。下に省略された言葉を補った現代語訳として最も適当なものを選べ。",
  opts:["せめてこの子がお礼を申し上げられる年齢であったなら、よかったでしょうに","この子がお礼を申し上げられる年齢になったら、改めてお返事いたしましょう","この子でさえお礼を申し上げられる年齢なのですから、ご遠慮には及びません","この子がお礼を申し上げられる年齢であれば、きっと喜ぶことでしょう"],
  a:1, why:"「ましかば」の後に「よからまし」などが省略された反実仮想。「だに」は最小限の希望「せめて〜だけでも」。"}
]},
{g:"まほし", items:[
 {no:"26", src:"東洋大", c:"◎", body:"いみじくさしいらへもせ【まほしき】こと多かれど、",
  q:"傍線部の文法的説明を選べ。",
  opts:["受身の助動詞","打消の助動詞","過去の助動詞","願望の助動詞","完了の助動詞","推量の助動詞","自発の助動詞","尊敬の助動詞","使役の助動詞","断定の助動詞"],
  a:4, why:"未然形接続、「〜たい」の願望。"},
 {no:"27", src:"明治大", c:"◎", body:"さやかに見給ひし昼寝の夢も、ゆくへ知ら【まほしく】、",
  q:"傍線部「まほしく」と同じ意味を表す語を選べ。",
  opts:["たし","べし","まじ","らし","ごとし"],
  a:1, why:"「まほし」と「たし」はともに願望。"}
]},
{g:"き・けり", items:[
 {no:"28", src:"九州大", conv:true, c:"○", body:"十六日に三毬杖（さんぎちょう）焼かれしに、誰々も参り【しか】ども、頭中将ばかり長橋へも昇らで出でけり。\n＊三毬杖：正月十五日・十八日に行われた火祭り。",
  q:"傍線部の文法的説明として最も適当なものを選べ。",
  opts:["過去の助動詞「き」の連体形","過去の助動詞「き」の已然形","サ変動詞「す」の連用形","強意の副助詞「し」"],
  a:2, why:"「ども」は已然形に付く。"},
 {no:"29", src:"早稲田大", c:"○", body:"・そこに古老の者の侍り【　】〈A〉を語らひて、昔のことを尋ね侍りしついでに、\n・かの井手の大臣の堂は、一年焼け侍りに【　】〈B〉。\n・また、かの井手川の汀につきて隙もなく侍り【　】〈C〉ば、花の盛りには黄金の堤などを築き渡したらむやうにて、他所にはすぐれてなむ侍り【　】〈D〉。",
  q:"次の空欄に入る助動詞「き」の組み合わせを選べ。",
  opts:["A:き　B:し　C:しか　D:き","A:し　B:しか　C:せ　D:し","A:しか　B:き　C:しか　D:き","A:し　B:き　C:しか　D:し","A:き　B:しか　C:せ　D:し"],
  a:4, why:"A「を」に続く準体の連体形、B文末の終止形、C「ば」に続く已然形（確定条件）、D「なむ」の結びで連体形。"},
 {no:"30", src:"横浜国立大", conv:true, c:"◎", body:"内にまゐりて、御鷹の失せたるよし奏したまふ時に、帝、ものものたまはせず。…たいだいしとおぼしたる【なりけり】と、われにもあらぬ心地して、かしこまりていますかりて、「この御鷹の、もとむるに、侍らぬことを、いかさまにかしはべらむ。などかおほせごともたまはぬ」と奏したまふ。",
  q:"傍線部を「けり」の用法に注意して現代語訳したものとして最も適当なものを選べ。",
  opts:["けしからぬとお思いになっていたのだった","けしからぬとお思いになっていたということだ","けしからぬとお思いになっていたのだなあ","けしからぬとお思いになっていたにちがいない"],
  a:3, why:"帝が何もおっしゃらない理由に初めて気づいた詠嘆の「けり」。「〜だなあ」「〜なことだよ」と訳出する。"},
 {no:"31", src:"関西学院大", conv:true, c:"◎", body:"来【　】ど、",
  q:"空欄には過去の助動詞「き」が入る。最も適当な形を選べ。",
  opts:["き","し","しか","せ"],
  a:3, why:"「ど」は已然形接続。カ変「来」には「こしか」と付く。"},
 {no:"32-1", src:"西南学院大", c:"○", body:"〈1〉昔思ひ出でられて、かきぞくらさ【るる】。\n〈2〉「これを主とうち縮みまゐらせてさぶらは【むずる】か」と、\n〈3〉「…おとなしくならせ給ひに【けり】」と見ゆ。",
  q:"傍線部1の助動詞の文法上の意味を選べ。",
  opts:["推量","詠嘆","過去","完了","強意","存続","適当","当然","自発","尊敬"],
  a:9, why:"心が暗くなる心情表現に付く自発（「ぞ」の結びで連体形）。"},
 {no:"32-2", src:"西南学院大", c:"◎", body:"〈1〉昔思ひ出でられて、かきぞくらさ【るる】。\n〈2〉「これを主とうち縮みまゐらせてさぶらは【むずる】か」と、\n〈3〉「…おとなしくならせ給ひに【けり】」と見ゆ。",
  q:"傍線部2の助動詞の文法上の意味を選べ。",
  opts:["推量","詠嘆","過去","完了","強意","存続","適当","当然","自発","尊敬"],
  a:1, why:"「これを主人として恐縮してお仕えすることになるのだろうか」の推量。"},
 {no:"32-3", src:"西南学院大", c:"○", body:"〈1〉昔思ひ出でられて、かきぞくらさ【るる】。\n〈2〉「これを主とうち縮みまゐらせてさぶらは【むずる】か」と、\n〈3〉「…おとなしくならせ給ひに【けり】」と見ゆ。",
  q:"傍線部3の助動詞の文法上の意味を選べ。",
  opts:["推量","詠嘆","過去","完了","強意","存続","適当","当然","自発","尊敬"],
  a:2, why:"会話文中の「けり」で詠嘆（大人びておなりになったなあ）。"},
 {no:"33", src:"北海道大", conv:true, c:"◎", body:"このおとど、これ大入道殿の御三郎、粟田殿とこそはきこえさすめり【　】〈1〉。長徳元年乙未五月二日、関白の宣旨かうぶらせたまひて、おなじ月の八日、亡せさせたまひに【　】〈2〉。大臣の位にて五年、関白と申して七日ぞおはしまし【　】〈3〉かし。",
  q:"文中の空欄には過去の助動詞「き」が入る。最も適当な形の組み合わせを選べ。",
  opts:["1:しか　2:き　3:し","1:き　2:き　3:し","1:しか　2:し　3:き","1:し　2:き　3:しか"],
  a:1, why:"1「こそ」の結びで已然形、2文末の終止形、3「ぞ」の結びで連体形。"},
 {no:"34", src:"青山学院大", c:"◎", body:"恋すてふ我が名はまだき立ちにけり人知れずこそ思ひそめ【　】",
  q:"歌中の空欄に入る語を選べ。",
  opts:["ア　けり","イ　ける","ウ　けむ","エ　しか","オ　なむ"],
  a:4, why:"「こそ」の結びで「き」の已然形「しか」。"},
 {no:"35", src:"早稲田大", c:"◎", body:"濁る瀬はしばしばかりぞみづ【し】あらば澄みなむとこそ頼み渡らめ",
  q:"傍線部と同じ品詞の語をあとから選べ。",
  opts:["イ　一門の運命【はや】尽きはて候ふ。","ロ　行く川の流れは絶えずして、【しかも】もとの水にあらず。","ハ　今は昔、竹取の翁といふものあり【けり】。","ニ　水を【だに】咽へ入れ給はず。","ホ　あな【う】。そらごとと思しめすか。"],
  a:4, why:"「水しあらば」の「し」は強意の副助詞。ニ「だに」も副助詞。イ「はや」は副詞、ロ「しかも」は接続詞、ハ「けり」は助動詞、ホ「う」は形容詞「憂し」の語幹。"}
]},
{g:"つ・ぬ", items:[
 {no:"36", src:"法政大", c:"◎", body:"弓馬の道まれなるばかり得【て】し人あらば、",
  q:"傍線部「て」の文法上の説明として適当なものを選べ。",
  opts:["動詞の活用語尾","形容動詞の活用語尾","副詞","助動詞","助詞"],
  a:4, why:"下二段「得」の連用形「え」＋完了「つ」の連用形「て」＋過去「き」の連体形「し」。"},
 {no:"37", src:"関西学院大", c:"◎", body:"予が居たりし所も奪はれて座し居【つ】べくもあらず。",
  q:"傍線部「つべく」の「つ」の助動詞の用法として適当なものを選べ。",
  opts:["イ　過去","ロ　推量","ハ　強意","ニ　勧誘","ホ　尊敬"],
  a:3, why:"下に推量系「べし」を伴う強意（確述用法）。"},
 {no:"38-1", src:"東北大", conv:true, c:"◎", body:"・南も北も、とり用ふるやうにはあら【ぬ】〈ア〉ものなり。\n・わが心にも慢ずるきざし出できて、せひに思ふ心もうすくなり【ぬ】〈イ〉。",
  q:"傍線部アの助動詞の終止形と文法的意味の組み合わせを選べ。",
  opts:["終止形「ず」・打消","終止形「ぬ」・完了","終止形「ぬ」・打消","終止形「ず」・完了"],
  a:1, why:"体言「もの」に続く打消「ず」の連体形。"},
 {no:"38-2", src:"東北大", conv:true, c:"◎", body:"・南も北も、とり用ふるやうにはあら【ぬ】〈ア〉ものなり。\n・わが心にも慢ずるきざし出できて、せひに思ふ心もうすくなり【ぬ】〈イ〉。",
  q:"傍線部イの助動詞の終止形と文法的意味の組み合わせを選べ。",
  opts:["終止形「ず」・打消","終止形「ぬ」・完了","終止形「ぬ」・打消","終止形「ず」・完了"],
  a:2, why:"連用形「なり」に付く完了「ぬ」の終止形。"},
 {no:"39", src:"同志社大", c:"◎", body:"「いづこや、いたう暮れ【ぬ】ほどぞよからむ。中納言は、まだ参らせたまはふにや」",
  q:"傍線部「ぬ」について、文法的意味・用法が同じものを選べ。",
  opts:["暮れぬれば参り【ぬ】。","咲き【ぬ】べきほどの梢","はや舟に乗れ。日も暮れ【ぬ】。","ものは少し覚ゆれど、腰なむ動かれ【ぬ】。","白波の上に漂ひ、浮き【ぬ】沈みぬ揺られければ"],
  a:4, why:"体言「ほど」に続く打消の連体形（まだひどく暗くならないうち）。4は「なむ」の結びで打消の連体形。他は完了。"}
]},
{g:"たり（完了）", items:[
 {no:"40", src:"関西大", c:"◎", body:"さてこの源三位入道頼政、この人一期の高名と覚えしことは、近衛院御在位の時、主上夜な夜な怯え魂ぎらせ給ふ（気絶なさる）事ありけり。御悩は丑の刻ばかりでありけるに、東三条の森の方より、黒雲一叢立ち来て御殿の上に覆へば、必ず怯えさせ給ひけり。先例により、武士に仰せて警固あるべしとて、源平両家のつはものどもの中を選ばせられけるに、頼政を選び出だされ【たり】〈ア〉けるとぞ聞えし。その時はいまだ兵庫守にてありけるが、召に応じて参内す。頼政は頼みきつ【たる】〈イ〉郎等遠江国住人猪早太ただ一人をぞ具し【たり】〈ウ〉ける。日頃人の申ししに違はず、御悩の刻限に及んで、東三条の森の方より、黒雲一叢立ち来て、御殿の上にたなびい【たり】〈エ〉。頼政きつと見上げ【たれ】〈オ〉ば、雲の中にあやしき姿あり。南無八幡大菩薩と、心の内に祈念して、よつ引いてひやうど射る。手ごたへしてはたとあたる。「得たり、をう」と矢叫びをこそし【たり】〈カ〉けれ。猪早太つつと寄り、落つるところを取つて押へて、続けさまに九刀ぞ刺い【たり】〈キ〉ける。その時上下手手火を点いて、これを御覧じ見給ふに、頭は猿、躯は狸、尾は蛇、手足は虎の姿なり。なく声鵼にぞ似【たり】〈ク〉ける。主上御感の余りに、獅子王といふ御剣を下されけり。…頃は四月十日あまりのことなれば、雲居にほととぎす二声三声音づれてぞ通りける。その時左大臣殿、「ほととぎす名をも雲居に上ぐるかな」と仰せられかけ【たり】〈ケ〉ければ、頼政右の膝をつき、左の袖を広げ、月を少し側目にかけつつ、「弓張月のいるにまかせて」と仕り、御剣を賜つて罷り出づ。「弓矢を取つてならびなきのみならず、歌道もすぐれ【たり】〈コ〉」とぞ、君も臣も御感ありける。",
  q:"完了の助動詞「たり」は、本来「てあり」のつづまったもので、「てある」「ている」のように動作・作用の継続や結果の残存ないし状態を表すこともある。ア〜コの十個の「たり」（活用形の区別を問わない）のうち、「てある」「ている」と訳す方がふさわしいものを四つ選ぶとすれば、その組み合わせはどれがよいか。",
  opts:["アイウキ","アウカク","アエオケ","アオカケ","イウクコ","イエキケ","イカキコ","ウエクコ","エオカコ","オキクケ"],
  a:5, why:"存続は イ「頼みきつたる」（頼みにしている）、ウ「具したりける」（連れていた）、ク「似たりける」（似ている）、コ「すぐれたり」（すぐれている）。他は動作の完了。"}
]},
{g:"けむ", items:[
 {no:"41", src:"甲南大", conv:true, c:"◎", body:"それもきのふけふの世間なれば、諸事にむつかしくやあり【けむ】、たたけどもたたけども音もせず。",
  q:"傍線部に用いられている助動詞の文法的意味を選べ。",
  opts:["過去推量","過去の原因推量","過去の伝聞・婉曲","現在推量"],
  a:1, why:"疑問の係助詞「や」を伴うが疑問語はなく、「何事も面倒だったのだろうか」の過去推量。"},
 {no:"42", src:"関東学院大", conv:true, c:"◎", body:"いづれの年にや、栖を此境に移す時、芭蕉一もとを植う。風土芭蕉の心にやかなひ【けん】、数珠の茎を備え、其葉茂りかさなりて庭を狭め、萱が軒端もかくるばかりなり。人呼て草庵の名とす。",
  q:"傍線部の文法的説明と、これと関連のある係助詞の組み合わせを選べ。",
  opts:["過去推量の助動詞「けむ」の連体形・係助詞「や」","過去推量の助動詞「けむ」の終止形・係助詞「や」","過去推量の助動詞「けむ」の已然形・係助詞「こそ」","過去の助動詞「けり」の未然形＋推量の助動詞「む」・係助詞「や」"],
  a:1, why:"係助詞「や」の結びで連体形。「けむ」は一語の助動詞。"},
 {no:"43", src:"立命館大", conv:true, c:"◎", body:"我ながら心弱くおぼえつつ、逢坂の関と聞けば、「宮も藁屋も果てしなく」と詠め過し【　】蝉丸のすみかも、関の清水にやどる我が面影は出で立つ足許よりうちはじめ、ならはぬ旅の装ひいとあはれにて、休らはるるに…",
  q:"空欄に入る助動詞として最も適当なものを選べ。",
  opts:["けむ","けめ","らむ","まし"],
  a:1, why:"「過し（過ぐし）」は連用形なので連用形接続、下に体言「蝉丸」が続くので連体形。蝉丸の事跡を伝え聞く過去伝聞・婉曲の「けむ」。「けめ」は已然形、「らむ」は終止形接続、「まし」は未然形接続。"}
]},
{g:"らむ", items:[
 {no:"44", src:"同志社大", c:"◎", body:"況んや、おとれ【らん】身にて褒美、なかなかかたはらいたかるべし。",
  q:"傍線部「らん」と同じ意味・用法のものを選べ。",
  opts:["筑紫の国に湯あみにまから【む】。","生け【らん】ほどは武にほこるべからず。","思はむ子を法師になした【らむ】こそ心ぐるしけれ。","白露の色はひとつをいかにして秋のこのはをちぢにそむ【らむ】","言はむかたなくむくつけげなる物出で来て、食ひかから【ん】としき。"],
  a:2, why:"「おとれらん」は四段已然形＋存続「り」の未然形「ら」＋婉曲「む」。2「生けらん」も同じ構造。4は現在推量「らむ」一語。"},
 {no:"45", src:"國學院大", c:"◎", body:"御供の人々さし寄りて、「いかなる人の途絶えを恨み給ひてか、かう時雨に濡れてはしも参り給へ【らむ】」など言ひて…",
  q:"傍線部の口語訳として最もふさわしいものを選べ。",
  opts:["ア　お会い申し上げるのだろう","イ　お参り申し上げるのだろう","ウ　おでかけなさったのだろう","エ　お会いなさったのだろう","オ　お参りしていらっしゃるのだろう","カ　おでかけしていらっしゃるのだろう"],
  a:5, why:"「給へ」（已然形）＋存続「り」の未然形「ら」＋推量「む」で「〜していらっしゃるのだろう」。"},
 {no:"46", src:"埼玉大", c:"◎", body:"「筑紫に御領多く侍れば、漢竹の笛の、事よろしく侍らん一つ召して給は【らん】〈イ〉。これ、身に取りてきはまれる望みにて侍れど、あやしの身には得がたき物にて、年来えまうけ侍らず」と云ふ。\n思ひの外に、いとあはれに覚えて、「いといとやすき事にこそ。速かに尋ねて、奉るべし。其の外、御用な【らん】〈ロ〉事は侍らずや。月日を送り給ふ【らん】〈ハ〉事も心にくからずこそ侍るに、などかは承らざ【らん】〈ニ〉」と云へば…",
  q:"傍線部イ〜ニの中から助動詞一語のものを選べ。",
  opts:["イ","ロ","ハ","ニ"],
  a:3, why:"終止形「給ふ」に付くハのみ現在推量「らむ」一語。イは動詞語尾＋「む」、ロは断定「なり」未然形＋「む」、ニは打消「ず」未然形＋「む」。"}
]},
{g:"なり・めり", items:[
 {no:"47", src:"立教大", c:"◎", body:"とかくおぼしたまふほどに、やうやう御さかりのほどにも、なりゆくにつけて、いとどあかぬ所なく光り添ひたまふぞ、げに見るかひあ【める】。",
  q:"次の傍線部の助動詞の意味を選べ。",
  opts:["伝聞","断定","完了","推定","自発"],
  a:4, why:"「あめる」は「あるめる」の撥音無表記で、推定「めり」の連体形（「ぞ」の結び）。"},
 {no:"48", src:"山口大", conv:true, c:"◎", body:"もろともなる人の所に帰りて、ものなどものするほどに、ある者ども、「この乾の方に火なむ見ゆるを、出でて見よ」など言ふ【なれ】ば、「唐土ぞ」など言ふなり。",
  q:"傍線部の助動詞の文法的説明として最も適当なものを選べ。",
  opts:["伝聞推定の助動詞「なり」の已然形","断定の助動詞「なり」の已然形","伝聞推定の助動詞「なり」の連体形","断定の助動詞「なり」の連体形"],
  a:1, why:"終止形「言ふ」に付く伝聞推定「なり」。「ば」に続く已然形。"}
]},
{g:"べし・まじ", items:[
 {no:"49", src:"青山学院大", c:"◎", body:"いづれにも、心ざし浅く、稽古工夫おろそかなる不堪無智の人の、けだかう幽遠の理離れたる境、おぼろげにも知る【べき】にあらずとなむ。",
  q:"傍線部にある助動詞「べき（べし）」と同じ意味の「べし」を含む文を選べ。",
  opts:["ア　舟に乗るべき所へわたる","イ　物ひと言ひおくべきことあり","ウ　家の作りやうは夏をむねとすべし","エ　今の世の人のよみぬべきことがらとは見えず","オ　をとこわづらひて心地死ぬべくおぼえけり"],
  a:1, why:"本文は「知ることができない」の可能。アも「舟に乗ることができる所」で可能。鎌倉期以降の可能の「べし」は、必ずしも打消を伴わない。イ当然、ウ適当、エ当然、オ推量。"},
 {no:"50", src:"大阪市立大", conv:true, c:"◎", body:"その人ならば、くるしかる【まじ】。入れ申せ。",
  q:"傍線部の現代語訳として最も適当なものを選べ。",
  opts:["差し支えないはずがない","差し支えないだろう","苦しめてはならない","苦しむことはできない"],
  a:2, why:"打消推量「まじ」。「くるし」は「差し支えがある」。"},
 {no:"51-1", src:"富山大", c:"◎", body:"〈a〉白河院の御時、九重の塔の金物を、牛の皮にて作れりといふこと、世に聞えて、修理したる人、定綱朝臣ことにあふ【べき】由、聞えたり。\n〈b〉「身のあればこそ、君にも仕へ奉れ。肝心失せて、黒白見分く【べき】心地も侍らず」といひもやらず、わななきけり。",
  q:"傍線部aの助動詞の意味を選べ。",
  opts:["推量","意志","可能","命令","適当"],
  a:1, why:"「定綱朝臣がきっと処罰にあうだろう」という世間の噂で推量。"},
 {no:"51-2", src:"富山大", c:"◎", body:"〈a〉白河院の御時、九重の塔の金物を、牛の皮にて作れりといふこと、世に聞えて、修理したる人、定綱朝臣ことにあふ【べき】由、聞えたり。\n〈b〉「身のあればこそ、君にも仕へ奉れ。肝心失せて、黒白見分く【べき】心地も侍らず」といひもやらず、わななきけり。",
  q:"傍線部bの助動詞の意味を選べ。",
  opts:["推量","意志","可能","命令","適当"],
  a:3, why:"打消を伴う可能（見分けることができない）。"},
 {no:"52", src:"名城大", c:"◎", body:"かくしつつ世は尽きぬべきにやと思さるるに、そのまたの日の暁より風いみじう吹き、潮高う満ちて、波の音荒きこと、巌も山も残る【まじき】けしきなり。",
  q:"次の傍線部の文法的説明を選べ。",
  opts:["文法上の区分でいえば、打消の形容詞である。","打消の推量を表す助動詞「まじ」の連用形である。","「まじき」の「き」は過去の助動詞「き」の連体形である。","打消の推量を表す助動詞「まじ」の連体形である。","打消の意志を表す助動詞「まじ」の連体形である。"],
  a:4, why:"体言「けしき」に続く打消推量の連体形（残らないだろう）。"}
]},
{g:"り", items:[
 {no:"53", src:"金城学院大短大部", c:"◎", body:"めづらしければにや、はじめの人よりは志深くおぼえて、人目もつつまず通ひにければ、親聞きつけて、「年ごろの人を持ち給へ【れ】ども、いかがはせむ」とて、許し住ます。",
  q:"傍線部の文法的説明として最も適切なものを選べ。",
  opts:["ア　動詞の活用語尾","イ　ていねいを表わす動詞","ウ　尊敬を表わす動詞","エ　尊敬の助動詞","オ　存続の助動詞"],
  a:5, why:"四段「給ふ」の已然形（エ段）に付く存続「り」の已然形。"},
 {no:"54", src:"センター試験", c:"◎", body:"この家主は財に富め【る】長者なれば、我がともがら、皆ここに集まりつどふ。さるを、窮鬼、などてこのあたりに近づき来し。",
  q:"傍線部の「る」と同じ「る」を一つ選べ。",
  opts:["冬はいかなる所にも住ま【る】","嘆けとて月やは物は思はす【る】","憂かりけ【る】人を初瀬の山おろしよ","風の音にぞおどろかれぬ【る】","ただ有明の月ぞ残れ【る】"],
  a:5, why:"四段已然形（エ段）に付く存続「り」の連体形。"}
]},
{g:"総合（終止形・意味・活用形）", items:[
 {no:"55-1", src:"現古館プリント", conv:true, c:"◎", body:"かの大納言、いづれの船にか乗ら【る】べき。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["る","らる","り","ら"], a:1, why:"大納言が主語で尊敬。「べし」は終止形接続。"},
 {no:"55-2", src:"現古館プリント", conv:true, c:"◎", body:"かの大納言、いづれの船にか乗ら【る】べき。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["受身","尊敬","可能","自発"], a:2, why:"大納言が主語で尊敬。「べし」は終止形接続。"},
 {no:"55-3", src:"現古館プリント", conv:true, c:"◎", body:"かの大納言、いづれの船にか乗ら【る】べき。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:3, why:"大納言が主語で尊敬。「べし」は終止形接続。"},
 {no:"56-1", src:"現古館プリント", conv:true, c:"◎", body:"ありがたきもの、舅にほめ【らるる】婿。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["る","らる","り","らるる"], a:2, why:"「舅に」があり受身。体言「婿」に続く連体形。"},
 {no:"56-2", src:"現古館プリント", conv:true, c:"◎", body:"ありがたきもの、舅にほめ【らるる】婿。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["受身","尊敬","可能","自発"], a:1, why:"「舅に」があり受身。体言「婿」に続く連体形。"},
 {no:"56-3", src:"現古館プリント", conv:true, c:"◎", body:"ありがたきもの、舅にほめ【らるる】婿。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"「舅に」があり受身。体言「婿」に続く連体形。"},
 {no:"57-1", src:"現古館プリント", conv:true, c:"◎", body:"けふは、都のみぞ思ひやら【るる】。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["る","らる","り","るる"], a:1, why:"心情語「思ひやる」に付く自発。係助詞「ぞ」の結びで連体形。"},
 {no:"57-2", src:"現古館プリント", conv:true, c:"◎", body:"けふは、都のみぞ思ひやら【るる】。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["受身","尊敬","可能","自発"], a:4, why:"心情語「思ひやる」に付く自発。係助詞「ぞ」の結びで連体形。"},
 {no:"57-3", src:"現古館プリント", conv:true, c:"◎", body:"けふは、都のみぞ思ひやら【るる】。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"心情語「思ひやる」に付く自発。係助詞「ぞ」の結びで連体形。"},
 {no:"58-1", src:"現古館プリント", conv:true, c:"◎", body:"知ら【ぬ】人の中にうち臥して、つゆまどろま【れ】ず。",
  q:"「ぬ」の助動詞の終止形を選べ。",
  opts:["ず","ぬ","に","な"], a:1, why:"体言「人」に続く打消「ず」の連体形。"},
 {no:"58-2", src:"現古館プリント", conv:true, c:"◎", body:"知ら【ぬ】人の中にうち臥して、つゆまどろま【れ】ず。",
  q:"「ぬ」の助動詞の意味を選べ。",
  opts:["打消","完了","強意","断定"], a:1, why:"体言「人」に続く打消「ず」の連体形。"},
 {no:"58-3", src:"現古館プリント", conv:true, c:"◎", body:"知ら【ぬ】人の中にうち臥して、つゆまどろま【れ】ず。",
  q:"「ぬ」の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"体言「人」に続く打消「ず」の連体形。"},
 {no:"58-4", src:"現古館プリント", conv:true, c:"◎", body:"知ら【ぬ】人の中にうち臥して、つゆまどろま【れ】ず。",
  q:"「れ」の助動詞の終止形を選べ。",
  opts:["る","らる","り","れり"], a:1, why:"打消「ず」を伴う可能。「ず」は未然形接続。"},
 {no:"58-5", src:"現古館プリント", conv:true, c:"◎", body:"知ら【ぬ】人の中にうち臥して、つゆまどろま【れ】ず。",
  q:"「れ」の助動詞の意味を選べ。",
  opts:["受身","尊敬","可能","自発"], a:3, why:"打消「ず」を伴う可能。「ず」は未然形接続。"},
 {no:"58-6", src:"現古館プリント", conv:true, c:"◎", body:"知ら【ぬ】人の中にうち臥して、つゆまどろま【れ】ず。",
  q:"「れ」の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:1, why:"打消「ず」を伴う可能。「ず」は未然形接続。"},
 {no:"59-1", src:"現古館プリント", conv:true, c:"◎", body:"その沢にかきつばたいとおもしろく咲き【たり】。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["たり","つ","ぬ","り"], a:1, why:"「咲いている」と訳す存続。文末の終止形。"},
 {no:"59-2", src:"現古館プリント", conv:true, c:"◎", body:"その沢にかきつばたいとおもしろく咲き【たり】。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["完了","存続","断定","過去"], a:2, why:"「咲いている」と訳す存続。文末の終止形。"},
 {no:"59-3", src:"現古館プリント", conv:true, c:"◎", body:"その沢にかきつばたいとおもしろく咲き【たり】。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:3, why:"「咲いている」と訳す存続。文末の終止形。"},
 {no:"60-1", src:"現古館プリント", conv:true, c:"◎", body:"下部に酒飲ま【する】ことは心すべきことなり。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["す","さす","しむ","する"], a:1, why:"「下部に」があり使役。体言「こと」に続く連体形。"},
 {no:"60-2", src:"現古館プリント", conv:true, c:"◎", body:"下部に酒飲ま【する】ことは心すべきことなり。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["使役","尊敬","受身","可能"], a:1, why:"「下部に」があり使役。体言「こと」に続く連体形。"},
 {no:"60-3", src:"現古館プリント", conv:true, c:"◎", body:"下部に酒飲ま【する】ことは心すべきことなり。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"「下部に」があり使役。体言「こと」に続く連体形。"},
 {no:"61-1", src:"現古館プリント", conv:true, c:"◎", body:"上、御覧じて、いみじう驚か【せ】たまふ。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["す","さす","しむ","せり"], a:1, why:"主語は帝で、下に「たまふ」を伴う尊敬（二重尊敬）。連用形。"},
 {no:"61-2", src:"現古館プリント", conv:true, c:"◎", body:"上、御覧じて、いみじう驚か【せ】たまふ。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["使役","尊敬","受身","自発"], a:2, why:"主語は帝で、下に「たまふ」を伴う尊敬（二重尊敬）。連用形。"},
 {no:"61-3", src:"現古館プリント", conv:true, c:"◎", body:"上、御覧じて、いみじう驚か【せ】たまふ。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:2, why:"主語は帝で、下に「たまふ」を伴う尊敬（二重尊敬）。連用形。"},
 {no:"62-1", src:"現古館プリント", conv:true, c:"◎", body:"童おろして、雪まろばし【させ】たまふ。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["す","さす","しむ","さする"], a:2, why:"童に雪を転がさせる使役。「たまふ」に続く連用形。"},
 {no:"62-2", src:"現古館プリント", conv:true, c:"◎", body:"童おろして、雪まろばし【させ】たまふ。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["使役","尊敬","受身","可能"], a:1, why:"童に雪を転がさせる使役。「たまふ」に続く連用形。"},
 {no:"62-3", src:"現古館プリント", conv:true, c:"◎", body:"童おろして、雪まろばし【させ】たまふ。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:2, why:"童に雪を転がさせる使役。「たまふ」に続く連用形。"},
 {no:"63-1", src:"現古館プリント", conv:true, c:"◎", body:"男はこの女をこそ得【め】と思ふ。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["む","むず","めり","まし"], a:1, why:"一人称（男）の意志。係助詞「こそ」の結びで已然形。"},
 {no:"63-2", src:"現古館プリント", conv:true, c:"◎", body:"男はこの女をこそ得【め】と思ふ。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["意志","推量","適当・勧誘","婉曲"], a:1, why:"一人称（男）の意志。係助詞「こそ」の結びで已然形。"},
 {no:"63-3", src:"現古館プリント", conv:true, c:"◎", body:"男はこの女をこそ得【め】と思ふ。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:5, why:"一人称（男）の意志。係助詞「こそ」の結びで已然形。"},
 {no:"64-1", src:"現古館プリント", conv:true, c:"◎", body:"「ししじらかしつる時はうたて侍るを、とくこそ試みさせ給は【め】。」",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["む","むず","めり","まし"], a:1, why:"相手に勧める適当・勧誘。「こそ」の結びで已然形。"},
 {no:"64-2", src:"現古館プリント", conv:true, c:"◎", body:"「ししじらかしつる時はうたて侍るを、とくこそ試みさせ給は【め】。」",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["意志","推量","適当・勧誘","婉曲"], a:3, why:"相手に勧める適当・勧誘。「こそ」の結びで已然形。"},
 {no:"64-3", src:"現古館プリント", conv:true, c:"◎", body:"「ししじらかしつる時はうたて侍るを、とくこそ試みさせ給は【め】。」",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:5, why:"相手に勧める適当・勧誘。「こそ」の結びで已然形。"},
 {no:"65-1", src:"現古館プリント", conv:true, c:"◎", body:"恋しから【む】をりをり取り出でて見たまへ。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["む","むず","めり","まし"], a:1, why:"体言「をり」に続く婉曲。連体形。"},
 {no:"65-2", src:"現古館プリント", conv:true, c:"◎", body:"恋しから【む】をりをり取り出でて見たまへ。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["意志","推量","仮定","婉曲"], a:4, why:"体言「をり」に続く婉曲。連体形。"},
 {no:"65-3", src:"現古館プリント", conv:true, c:"◎", body:"恋しから【む】をりをり取り出でて見たまへ。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"体言「をり」に続く婉曲。連体形。"},
 {no:"66-1", src:"現古館プリント", conv:true, c:"◎", body:"この月の十五日に、かのもとの国より迎へに人々まうで来【むず】。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["むず","む","むずる","めり"], a:1, why:"三人称主語の推量。文末の終止形。"},
 {no:"66-2", src:"現古館プリント", conv:true, c:"◎", body:"この月の十五日に、かのもとの国より迎へに人々まうで来【むず】。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["意志","推量","適当・勧誘","婉曲"], a:2, why:"三人称主語の推量。文末の終止形。"},
 {no:"66-3", src:"現古館プリント", conv:true, c:"◎", body:"この月の十五日に、かのもとの国より迎へに人々まうで来【むず】。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:3, why:"三人称主語の推量。文末の終止形。"},
 {no:"67-1", src:"現古館プリント", conv:true, c:"◎", body:"思はむ子を法師になしたら【む】こそ心ぐるしけれ。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["む","むず","めり","まし"], a:1, why:"「こそ」の前の体言相当の位置にあり婉曲。連体形。"},
 {no:"67-2", src:"現古館プリント", conv:true, c:"◎", body:"思はむ子を法師になしたら【む】こそ心ぐるしけれ。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["意志","推量","仮定","婉曲"], a:4, why:"「こそ」の前の体言相当の位置にあり婉曲。連体形。"},
 {no:"67-3", src:"現古館プリント", conv:true, c:"◎", body:"思はむ子を法師になしたら【む】こそ心ぐるしけれ。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"「こそ」の前の体言相当の位置にあり婉曲。連体形。"},
 {no:"68-1", src:"現古館プリント", conv:true, c:"◎", body:"「潮満ち【ぬ】。風も吹き【ぬ】べし。」",
  q:"「ぬ①」の助動詞の終止形を選べ。",
  opts:["ぬ","ず","つ","なり"], a:1, why:"連用形「満ち」に付く完了。文末の終止形。"},
 {no:"68-2", src:"現古館プリント", conv:true, c:"◎", body:"「潮満ち【ぬ】。風も吹き【ぬ】べし。」",
  q:"「ぬ①」の助動詞の意味を選べ。",
  opts:["完了","打消","強意","存続"], a:1, why:"連用形「満ち」に付く完了。文末の終止形。"},
 {no:"68-3", src:"現古館プリント", conv:true, c:"◎", body:"「潮満ち【ぬ】。風も吹き【ぬ】べし。」",
  q:"「ぬ①」の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:3, why:"連用形「満ち」に付く完了。文末の終止形。"},
 {no:"68-4", src:"現古館プリント", conv:true, c:"◎", body:"「潮満ち【ぬ】。風も吹き【ぬ】べし。」",
  q:"「ぬ②」の助動詞の終止形を選べ。",
  opts:["ぬ","ず","つ","なり"], a:1, why:"下に推量系「べし」を伴う強意（確述用法）。終止形。"},
 {no:"68-5", src:"現古館プリント", conv:true, c:"◎", body:"「潮満ち【ぬ】。風も吹き【ぬ】べし。」",
  q:"「ぬ②」の助動詞の意味を選べ。",
  opts:["完了","打消","強意","存続"], a:3, why:"下に推量系「べし」を伴う強意（確述用法）。終止形。"},
 {no:"68-6", src:"現古館プリント", conv:true, c:"◎", body:"「潮満ち【ぬ】。風も吹き【ぬ】べし。」",
  q:"「ぬ②」の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:3, why:"下に推量系「べし」を伴う強意（確述用法）。終止形。"},
 {no:"69-1", src:"現古館プリント", conv:true, c:"◎", body:"今すでに五年を経【たり】。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["たり","り","つ","ぬ"], a:1, why:"「五年を過ごしてしまった」と訳す完了。文末の終止形。"},
 {no:"69-2", src:"現古館プリント", conv:true, c:"◎", body:"今すでに五年を経【たり】。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["完了","存続","断定","過去"], a:1, why:"「五年を過ごしてしまった」と訳す完了。文末の終止形。"},
 {no:"69-3", src:"現古館プリント", conv:true, c:"◎", body:"今すでに五年を経【たり】。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:3, why:"「五年を過ごしてしまった」と訳す完了。文末の終止形。"},
 {no:"70-1", src:"現古館プリント", conv:true, c:"◎", body:"袖ひちて　むすびし水の　こほれるを　春立つけふの　風やとく【らむ】",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["らむ","らし","り","む"], a:1, why:"今ごろ解かしているだろうか、という現在推量。係助詞「や」の結びで連体形。"},
 {no:"70-2", src:"現古館プリント", conv:true, c:"◎", body:"袖ひちて　むすびし水の　こほれるを　春立つけふの　風やとく【らむ】",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["現在推量","現在の原因推量","伝聞","婉曲"], a:1, why:"今ごろ解かしているだろうか、という現在推量。係助詞「や」の結びで連体形。"},
 {no:"70-3", src:"現古館プリント", conv:true, c:"◎", body:"袖ひちて　むすびし水の　こほれるを　春立つけふの　風やとく【らむ】",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"今ごろ解かしているだろうか、という現在推量。係助詞「や」の結びで連体形。"},
 {no:"71-1", src:"現古館プリント", conv:true, c:"◎", body:"洛陽に牡丹の花咲く【らむ】こと、唐土の文に見えたり。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["らむ","らし","り","む"], a:1, why:"下に体言「こと」を伴う婉曲。連体形。"},
 {no:"71-2", src:"現古館プリント", conv:true, c:"◎", body:"洛陽に牡丹の花咲く【らむ】こと、唐土の文に見えたり。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["現在推量","現在の原因推量","伝聞","婉曲"], a:4, why:"下に体言「こと」を伴う婉曲。連体形。"},
 {no:"71-3", src:"現古館プリント", conv:true, c:"◎", body:"洛陽に牡丹の花咲く【らむ】こと、唐土の文に見えたり。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"下に体言「こと」を伴う婉曲。連体形。"},
 {no:"72-1", src:"現古館プリント", conv:true, c:"◎", body:"など春過ぎて花の咲く【らむ】。",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["らむ","らし","り","む"], a:1, why:"疑問の副詞「など」を伴う現在の原因推量。「など」の結びで連体形。"},
 {no:"72-2", src:"現古館プリント", conv:true, c:"◎", body:"など春過ぎて花の咲く【らむ】。",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["現在推量","現在の原因推量","伝聞","婉曲"], a:2, why:"疑問の副詞「など」を伴う現在の原因推量。「など」の結びで連体形。"},
 {no:"72-3", src:"現古館プリント", conv:true, c:"◎", body:"など春過ぎて花の咲く【らむ】。",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"疑問の副詞「など」を伴う現在の原因推量。「など」の結びで連体形。"},
 {no:"73-1", src:"現古館プリント", conv:true, c:"◎", body:"秋やくるつゆやまがふと思ふまであるは涙のふるにぞあり【ける】",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["けり","き","けむ","ける"], a:1, why:"和歌の中なので詠嘆。「ぞ」の結びで連体形。"},
 {no:"73-2", src:"現古館プリント", conv:true, c:"◎", body:"秋やくるつゆやまがふと思ふまであるは涙のふるにぞあり【ける】",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["過去","詠嘆","伝聞","推定"], a:2, why:"和歌の中なので詠嘆。「ぞ」の結びで連体形。"},
 {no:"73-3", src:"現古館プリント", conv:true, c:"◎", body:"秋やくるつゆやまがふと思ふまであるは涙のふるにぞあり【ける】",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"和歌の中なので詠嘆。「ぞ」の結びで連体形。"},
 {no:"74-1", src:"現古館プリント", conv:true, c:"◎", body:"おのが琵琶の音弾き伝ふべき人、天の下には君一人なむものしたまひ【ける】",
  q:"傍線部の助動詞の終止形を選べ。",
  opts:["けり","き","けむ","ける"], a:1, why:"地の文なので過去。「なむ」の結びで連体形。"},
 {no:"74-2", src:"現古館プリント", conv:true, c:"◎", body:"おのが琵琶の音弾き伝ふべき人、天の下には君一人なむものしたまひ【ける】",
  q:"傍線部の助動詞の意味を選べ。",
  opts:["過去","詠嘆","伝聞","推定"], a:1, why:"地の文なので過去。「なむ」の結びで連体形。"},
 {no:"74-3", src:"現古館プリント", conv:true, c:"◎", body:"おのが琵琶の音弾き伝ふべき人、天の下には君一人なむものしたまひ【ける】",
  q:"傍線部の助動詞の活用形を選べ。",
  opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4, why:"地の文なので過去。「なむ」の結びで連体形。"},
 {no:"75", src:"早稲田大", c:"◎", multi:true, body:"ａ　「かう音もせず、みづからも来ず、人をも奉れたまは【ぬ】こと」などいふ。\nｂ　心地に思ふことなれば、くやしと思ひながら、とかく思ひみだる【る】に、\nｃ　人に知ら【れ】たまはで、異ごとをもしたまへ。\nｄ　夜ふけて帰りたまふに、いかむとあれば、方ふたがりたれば、みな人々つづきて、たがへにい【ぬ】。\nｅ　「たれぞ」といへば、「尉の君に、もの聞え【む】」といふを、さしのぞきて見れば、この女の人なり。\nｆ　ようさり、いきて見るに、いとまがまがしくな【む】。",
  q:"傍線部から助動詞を三つ選べ。",
  opts:["ａ　たまは【ぬ】","ｂ　思ひみだる【る】","ｃ　知ら【れ】","ｄ　たがへにい【ぬ】","ｅ　もの聞え【む】","ｆ　まがまがしくな【む】"],
  a:[1,3,5], why:"ａは打消「ず」の連体形、ｃは受身の「る」、ｅは意志の「む」。ｂは下二段動詞「思ひ乱る」の連体形の活用語尾、ｄはナ変「往ぬ」の終止形の活用語尾、ｆは係助詞「なむ」の一部。"}
]}
];

/* 同じ本文の枝問（7-1, 7-2 …）は一つの出題にまとめる */
function mergeParts(items){
  const out = [], map = {};
  items.forEach(it => {
    const base = it.no.split("-")[0];
    if (it.no.includes("-")){
      if (!map[base]){ map[base] = {no:base, src:it.src, body:it.body, parts:[]}; out.push(map[base]); }
      map[base].parts.push(it);
    } else out.push({no:it.no, src:it.src, body:it.body, parts:[it]});
  });
  return out;
}
const JDQ = JD.map(g => ({g:g.g, qs:mergeParts(g.items)}));
const JD_ALL = [];
JDQ.forEach(g => g.qs.forEach(q => JD_ALL.push({g:g.g, d:q})));

/* 助動詞の稽古：活用表・意味・識別基準
   conj＝［未然・連用・終止・連体・已然・命令］。各枠は許容する答えの配列。"○"＝その形なし
   only:"conj" ＝ 活用表だけ（意味・識別基準は同じ組の代表で問うため）
   jd＝この分野の最後に解く、既存の問題群（JDのグループ名） */
const JDR = [
{g:"る・らる", jd:"る・らる", units:[
 {name:"る", kata:"下二段型", conj:[["れ"],["れ"],["る"],["るる"],["るれ"],["れよ"]],
  pool:["格助詞「に」がある、または補える","主語が偉い人である","知覚動詞・心情語に付く","打消の語を伴う（平安期までは必ず）","下に体言を伴う"],
  meanings:[
   {n:"受身", acc:["受身","受け身"], k:"格助詞「に」がある、または補える"},
   {n:"尊敬", acc:["尊敬"], k:"主語が偉い人である"},
   {n:"可能", acc:["可能"], k:"打消の語を伴う（平安期までは必ず）"},
   {n:"自発", acc:["自発"], k:"知覚動詞・心情語に付く"}]},
 {name:"らる", kata:"下二段型", only:"conj",
  conj:[["られ"],["られ"],["らる"],["らるる"],["らるれ"],["られよ"]]}
]},
{g:"す・さす・しむ", jd:"す・さす・しむ", units:[
 {name:"す", kata:"下二段型", conj:[["せ"],["せ"],["す"],["する"],["すれ"],["せよ"]],
  pool:["下に尊敬語を伴わない","下に尊敬語を伴い、主語が偉い人自身である","打消の語を伴う","下に体言を伴う"],
  meanings:[
   {n:"使役", acc:["使役"], k:"下に尊敬語を伴わない"},
   {n:"尊敬", acc:["尊敬"], k:"下に尊敬語を伴い、主語が偉い人自身である"}]},
 {name:"さす", kata:"下二段型", only:"conj",
  conj:[["させ"],["させ"],["さす"],["さする"],["さすれ"],["させよ"]]},
 {name:"しむ", kata:"下二段型", only:"conj",
  conj:[["しめ"],["しめ"],["しむ"],["しむる"],["しむれ"],["しめよ"]]}
]},
{g:"ず", jd:"ず", units:[
 {name:"ず", kata:"特殊型",
  conj2:[[["ざら"],["な","○"]],[["ざり"],["ず"]],[["○"],["ず"]],[["ざる"],["ぬ"]],[["ざれ"],["ね"]],[["ざれ"],["○"]]],
  meanings:[{n:"打消", acc:["打消","打ち消し","うちけし"]}]}
]},
{g:"む・むず", jd:"む・むず", units:[
 {name:"む", kata:"四段型", conj:[["○"],["○"],["む"],["む"],["め"],["○"]],
  pool:["一人称主語の場合に多い","二人称主語の場合に多い","三人称主語の場合に多い","下に「、」や体言を伴う","下に助詞を伴う"],
  meanings:[
   {n:"意志", acc:["意志"], k:"一人称主語の場合に多い"},
   {n:"適当・勧誘", acc:["適当・勧誘","適当","勧誘","適当勧誘"], k:"二人称主語の場合に多い"},
   {n:"推量", acc:["推量"], k:"三人称主語の場合に多い"},
   {n:"婉曲", acc:["婉曲"], k:"下に「、」や体言を伴う"},
   {n:"仮定", acc:["仮定"], k:"下に助詞を伴う"}]},
 {name:"むず", kata:"サ変型", only:"conj",
  conj:[["○"],["○"],["むず"],["むずる"],["むずれ"],["○"]]}
]},
{g:"じ", jd:"じ", units:[
 {name:"じ", kata:"特殊型", conj:[["○"],["○"],["じ"],["じ"],["じ"],["○"]],
  pool:["一人称主語の場合に多い","三人称主語の場合に多い","下に体言を伴う","打消の語を伴う"],
  meanings:[
   {n:"打消意志", acc:["打消意志","打ち消し意志","うちけしいし"], k:"一人称主語の場合に多い"},
   {n:"打消推量", acc:["打消推量","打ち消し推量","うちけしすいりょう"], k:"三人称主語の場合に多い"}]}
]},
{g:"まし", jd:"まし", units:[
 {name:"まし", kata:"特殊型",
  conj:[["ましか","ませ"],["○"],["まし"],["まし"],["ましか"],["○"]],
  pool:["「〜ば・せば・なば・ませば・ましかば」の条件句を伴う","疑問語（いかに・なに・や・か）を伴う","下に体言を伴う","主語が偉い人である"],
  meanings:[
   {n:"反実仮想", acc:["反実仮想"], k:"「〜ば・せば・なば・ませば・ましかば」の条件句を伴う"},
   {n:"ためらいの意志", acc:["ためらいの意志","ためらい"], k:"疑問語（いかに・なに・や・か）を伴う"}]}
]},
{g:"まほし・たし", jd:"まほし", units:[
 {name:"まほし", kata:"シク活用型",
  conj2:[[["まほしから","から"],["まほしく","く"]],[["まほしかり","かり"],["まほしく","く"]],[["○"],["まほし"]],[["まほしかる","かる"],["まほしき","き"]],[["○"],["まほしけれ","けれ"]],[["○"],["○"]]],
  meanings:[{n:"願望", acc:["願望","希望"]}]},
 {name:"たし", kata:"ク活用型",
  conj2:[[["たから","から"],["たく","く"]],[["たかり","かり"],["たく","く"]],[["○"],["たし"]],[["たかる","かる"],["たき","き"]],[["○"],["たけれ","けれ"]],[["○"],["○"]]],
  meanings:[{n:"願望", acc:["願望","希望"]}]}
]},
{g:"き・けり", jd:"き・けり", units:[
 {name:"き", kata:"特殊型", conj:[["せ"],["○"],["き"],["し"],["しか"],["○"]],
  meanings:[{n:"過去", acc:["過去","体験過去"]}]},
 {name:"けり", kata:"ラ変型", conj:[["けら"],["○"],["けり"],["ける"],["けれ"],["○"]],
  pool:["地の文にある","和歌・会話文・手紙の中にある","下に体言を伴う","打消の語を伴う"],
  meanings:[
   {n:"過去", acc:["過去","伝聞過去"], k:"地の文にある"},
   {n:"詠嘆", acc:["詠嘆","えいたん"], k:"和歌・会話文・手紙の中にある"}]}
]},
{g:"つ・ぬ", jd:"つ・ぬ", units:[
 {name:"つ", kata:"下二段型", conj:[["て"],["て"],["つ"],["つる"],["つれ"],["てよ"]],
  pool:["下に推量系の助動詞を伴う","それ以外の場合","下に体言を伴う","主語が偉い人である"],
  meanings:[
   {n:"強意", acc:["強意","確述"], k:"下に推量系の助動詞を伴う"},
   {n:"完了", acc:["完了"], k:"それ以外の場合"}]},
 {name:"ぬ", kata:"ナ変型", conj:[["な"],["に"],["ぬ"],["ぬる"],["ぬれ"],["ね"]],
  pool:["下に推量系の助動詞を伴う","それ以外の場合","下に体言を伴う","主語が偉い人である"],
  meanings:[
   {n:"強意", acc:["強意","確述"], k:"下に推量系の助動詞を伴う"},
   {n:"完了", acc:["完了"], k:"それ以外の場合"}]}
]},
{g:"たり（完了）", jd:"たり（完了）", units:[
 {name:"たり", kata:"ラ変型", conj:[["たら"],["たり"],["たり"],["たる"],["たれ"],["たれ"]],
  pool:["「〜ている・ていた」と訳せる（動作の継続）","存続で訳すと不自然になる（動作の終了）","下に体言を伴う","打消の語を伴う"],
  meanings:[
   {n:"存続", acc:["存続"], k:"「〜ている・ていた」と訳せる（動作の継続）"},
   {n:"完了", acc:["完了"], k:"存続で訳すと不自然になる（動作の終了）"}]}
]},
{g:"り", jd:"り", units:[
 {name:"り", kata:"ラ変型", conj:[["ら"],["り"],["り"],["る"],["れ"],["れ"]],
  pool:["「〜ている・ていた」と訳せる（動作の継続）","存続で訳すと不自然になる（動作の終了）","下に体言を伴う","主語が偉い人である"],
  meanings:[
   {n:"存続", acc:["存続"], k:"「〜ている・ていた」と訳せる（動作の継続）"},
   {n:"完了", acc:["完了"], k:"存続で訳すと不自然になる（動作の終了）"}]}
]},
{g:"けむ", jd:"けむ", units:[
 {name:"けむ", kata:"四段型", conj:[["○"],["○"],["けむ"],["けむ"],["けめ"],["○"]],
  pool:["下に体言を伴う","三人称主語の場合に多い","疑問語を伴う場合が多い","打消の語を伴う"],
  meanings:[
   {n:"過去伝聞・過去婉曲", acc:["過去伝聞・過去婉曲","過去伝聞","過去婉曲","伝聞・婉曲"], k:"下に体言を伴う"},
   {n:"過去推量", acc:["過去推量"], k:"三人称主語の場合に多い"},
   {n:"過去の原因推量", acc:["過去の原因推量","原因推量"], k:"疑問語を伴う場合が多い"}]}
]},
{g:"らむ・らし", jd:"らむ", units:[
 {name:"らむ", kata:"四段型", conj:[["○"],["○"],["らむ"],["らむ"],["らめ"],["○"]],
  pool:["上に音の存在を示す語がある","下に体言を伴う","三人称主語の場合に多い","疑問・反語の語を伴う"],
  meanings:[
   {n:"伝聞", acc:["伝聞"], k:"上に音の存在を示す語がある"},
   {n:"婉曲", acc:["婉曲"], k:"下に体言を伴う"},
   {n:"現在推量", acc:["現在推量"], k:"三人称主語の場合に多い"},
   {n:"現在の原因推量", acc:["現在の原因推量","原因推量"], k:"疑問・反語の語を伴う"}]},
 {name:"らし", kata:"特殊型", conj:[["○"],["○"],["らし"],["らし"],["らし"],["○"]],
  meanings:[{n:"推定", acc:["推定"]}]}
]},
{g:"なり（伝聞推定）・めり", jd:"なり・めり", units:[
 {name:"なり", kata:"ラ変型", conj:[["○"],["なり"],["なり"],["なる"],["なれ"],["○"]],
  pool:["直前に音声を表す語を伴う","主に聴覚を根拠とする","主に視覚を根拠とする","下に体言を伴う"],
  meanings:[
   {n:"伝聞", acc:["伝聞"], k:"直前に音声を表す語を伴う"},
   {n:"推定", acc:["推定"], k:"主に聴覚を根拠とする"}]},
 {name:"めり", kata:"ラ変型", conj:[["○"],["めり"],["めり"],["める"],["めれ"],["○"]],
  pool:["主に視覚を根拠とする","下に体言を伴う","主に聴覚を根拠とする","打消の語を伴う"],
  meanings:[
   {n:"推定", acc:["推定"], k:"主に視覚を根拠とする"},
   {n:"婉曲", acc:["婉曲"], k:"下に体言を伴う"}]}
]},
{g:"べし・まじ", jd:"べし・まじ", units:[
 {name:"べし", kata:"ク活用型",
  conj2:[[["べから","から"],["べく","く"]],[["べかり","かり"],["べく","く"]],[["○"],["べし"]],[["べかる","かる"],["べき","き"]],[["○"],["べけれ","けれ"]],[["○"],["○"]]],
  pool:["まずこれで訳してみる","意味が強い場合（〜よう、〜たい）","意味が強い場合（〜なはずだ）","意味が強い場合（〜せよ）","意味が弱い場合（〜のがよい）","意味が弱い場合（〜だろう）"],
  meanings:[
   {n:"可能", acc:["可能"], k:"まずこれで訳してみる"},
   {n:"意志", acc:["意志"], k:"意味が強い場合（〜よう、〜たい）"},
   {n:"当然", acc:["当然"], k:"意味が強い場合（〜なはずだ）"},
   {n:"命令", acc:["命令"], k:"意味が強い場合（〜せよ）"},
   {n:"適当", acc:["適当"], k:"意味が弱い場合（〜のがよい）"},
   {n:"推量", acc:["推量"], k:"意味が弱い場合（〜だろう）"}]},
 {name:"まじ", kata:"シク活用型",
  conj2:[[["まじから","から"],["まじく","く"]],[["まじかり","かり"],["まじく","く"]],[["○"],["まじ"]],[["まじかる","かる"],["まじき","き"]],[["○"],["まじけれ","けれ"]],[["○"],["○"]]],
  pool:["「べし」の可能に対応する","「べし」の意志に対応する","「べし」の当然に対応する","「べし」の命令に対応する","「べし」の適当に対応する","「べし」の推量に対応する"],
  meanings:[
   {n:"不可能", acc:["不可能"], k:"「べし」の可能に対応する"},
   {n:"打消意志", acc:["打消意志","打ち消し意志"], k:"「べし」の意志に対応する"},
   {n:"打消当然", acc:["打消当然","打ち消し当然"], k:"「べし」の当然に対応する"},
   {n:"禁止", acc:["禁止"], k:"「べし」の命令に対応する"},
   {n:"不適当", acc:["不適当"], k:"「べし」の適当に対応する"},
   {n:"打消推量", acc:["打消推量","打ち消し推量"], k:"「べし」の推量に対応する"}]}
]},
{g:"なり（断定）・たり（断定）・ごとし", units:[
 {name:"なり（断定）", kata:"ナリ活用型",
  conj:[["なら"],["なり","に"],["なり"],["なる"],["なれ"],["なれ"]],
  pool:["直前に場所・方角などを伴う","それ以外の場合","下に推量系の助動詞を伴う","主語が偉い人である"],
  meanings:[
   {n:"所在・存在", acc:["所在・存在","所在","存在"], k:"直前に場所・方角などを伴う"},
   {n:"断定", acc:["断定"], k:"それ以外の場合"}]},
 {name:"たり（断定）", kata:"タリ活用型",
  conj:[["たら"],["たり","と"],["たり"],["たる"],["たれ"],["たれ"]],
  meanings:[{n:"断定", acc:["断定"]}]},
 {name:"ごとし", kata:"ク活用型",
  conj:[["ごとく"],["ごとく"],["ごとし"],["ごとき"],["○"],["○"]],
  pool:["同等関係が成り立つ","同等関係が成り立たない","下に体言を伴う","打消の語を伴う"],
  meanings:[
   {n:"例示", acc:["例示"], k:"同等関係が成り立つ"},
   {n:"比況", acc:["比況"], k:"同等関係が成り立たない"}]}
]},
{g:"総合演習", jd:"総合（終止形・意味・活用形）", units:[]}
];


/* ==================== 用言 ==================== */
/* 用言：現古館プリントより　no＝大問番号　【】＝傍線部　《》＝囲みの語　\n＝改行 */
const YG = [
{g:"活用の種類", items:[
 {no:"10-1", src:"國學院大", c:"◎", body:"・苦しき目見せ給ふと、【恨み】給へるも、さぞおぼさるらむかし。\n・何わざをして、知る人なき世界に【おはす】らむを、とぶらひきこえにまうでて、",
  q:"「恨み」の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:1,
  why:"「恨む」はマ行四段活用。「恨み」は連用形。"},
 {no:"10-2", src:"國學院大", c:"◎", body:"・苦しき目見せ給ふと、【恨み】給へるも、さぞおぼさるらむかし。\n・何わざをして、知る人なき世界に【おはす】らむを、とぶらひきこえにまうでて、",
  q:"「おはす」の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:6,
  why:"「おはす」はサ行変格活用。"},
 {no:"13", src:"東洋大", c:"◎", body:"かくなど言ひて、けしきも見むと思ひて、元の人のがり【往ぬ】。",
  q:"傍線部の語の活用の種類を選べ。", opts:["ナ行下一段活用","ナ行下二段活用","ナ行四段活用","ナ行変格活用","ナ行上一段活用"], a:4,
  why:"「往ぬ（去ぬ）」は「死ぬ」と同じくナ行変格活用。"},
 {no:"14", src:"早稲田大", c:"◎", body:"出家して【いまそかり】ける。",
  q:"傍線部の語の活用の種類を選べ。", opts:["ラ行四段活用","ラ行上一段活用","ラ行上二段活用","ラ行下二段活用","ラ行変格活用"], a:5,
  why:"「いまそかり（いますがり）」は「あり・をり・侍り」と同じラ行変格活用。"},
 {no:"15", src:"東洋大", c:"◎", body:"【見れ】ば、あてにここしき人の、日ごろ物を思ひければ、少し面痩せて、いとあはれなり。",
  q:"傍線部の語の活用の種類を選べ。", opts:["マ行下一段活用","マ行下二段活用","マ行四段活用","マ行上一段活用","マ行上二段活用"], a:4,
  why:"「見る」はマ行上一段活用。「見れ」は已然形。"},
 {no:"16", src:"青山学院大", c:"◎", body:"筑紫人の旅に【死し】てこのものになりたりと、世の諺にいへりけり。",
  q:"傍線部の語の活用の種類を選べ。", opts:["シク活用","ナ行変格活用","ナ行四段活用","サ行四段活用","サ行変格活用"], a:5,
  why:"「死す」はサ行変格活用。ナ変の「死ぬ」ではない。"},
 {no:"17", src:"共立女子大", c:"◎", body:"Ａ　例のごと御遊び【あり】。\nＢ　あはれがりたまひて、うへに【召しあげ】たまふ。\nＣ　人々もよく酔ひたるほどにて、酔ひ泣きいとになく【す】。",
  q:"傍線部の語の活用の種類の組み合わせを選べ。",
  opts:["Ａ：ラ行変格活用　Ｂ：ガ行下一段活用　Ｃ：サ行四段活用","Ａ：ラ行四段活用　Ｂ：マ行上一段活用　Ｃ：サ行変格活用","Ａ：ラ行変格活用　Ｂ：ガ行下二段活用　Ｃ：サ行変格活用","Ａ：ア行四段活用　Ｂ：マ行上二段活用　Ｃ：サ行四段活用"], a:3,
  why:"Ａ「あり」はラ変、Ｂ「召しあぐ」はガ行下二段、Ｃ「す」はサ変。"},
 {no:"19", src:"武蔵大", c:"◎", body:"かの昔の三人、今いかなる菩薩にて、いづれの仏の御国にか【いまそかる】らん。",
  q:"傍線部の語と活用の種類が同じものを選べ。",
  opts:["音す","覚ゆ","取る","侍り","見る","似る","射る","入る","居る"], a:4,
  why:"「いまそかり」はラ変。選択肢でラ変は「侍り」。「音す」はサ変、「覚ゆ」は下二段、「取る・入る」は四段、「見る・似る・射る・居る」は上一段。"},
 {no:"20", src:"日本大", c:"◎", body:"母、一尺の鏡を【鋳】させて、え率て参らぬ代はりにとて、僧を出だし立てて初瀬に詣でさすめり。",
  q:"傍線部の語と活用の行と種類が同じものを選べ。",
  opts:["似る","射る","入る","居る"], a:2,
  why:"「鋳る」はヤ行上一段。同じヤ行上一段は「射る」。「似る」はナ行上一段、「居る」はワ行上一段、「入る」はラ行四段。"},
 {no:"23-1", src:"関西学院大", c:"◎", body:"朝廷に力人ありと聞き、「【試み】む」と念ひ、来たりて大宮の辺りに【居り】。",
  q:"「試み」の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:2,
  why:"「試みる」はマ行上一段活用。"},
 {no:"23-2", src:"関西学院大", c:"◎", body:"朝廷に力人ありと聞き、「【試み】む」と念ひ、来たりて大宮の辺りに【居り】。",
  q:"「居り」の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:6,
  why:"「居り（をり）」はラ行変格活用。"},
 {no:"36", src:"早稲田大", c:"◎", body:"かひなく【あり経れ】ど、",
  q:"傍線部の語の活用の種類を選べ。", opts:["ラ行変格活用","ハ行四段活用","ラ行四段活用","ハ行下二段活用","ラ行下二段活用"], a:4,
  why:"「あり経（ふ）」は「経」と同じハ行下二段活用。「経れ」は已然形。"}
]},
{g:"行・種類・活用形", items:[
 {no:"18-1", src:"國學院大", c:"◎", body:"はだかなる人ぞ【二人居たる】。",
  q:"傍線部に含まれる動詞の活用の行を選べ。", opts:["ア行","タ行","ハ行","ヤ行","ラ行","ワ行"], a:6,
  why:"動詞は「居る（ゐる）」。ワ行。"},
 {no:"18-2", src:"國學院大", c:"◎", body:"はだかなる人ぞ【二人居たる】。",
  q:"その動詞の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:2,
  why:"「居る」はワ行上一段活用。"},
 {no:"18-3", src:"國學院大", c:"◎", body:"はだかなる人ぞ【二人居たる】。",
  q:"その動詞の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:2,
  why:"存続「たり」は連用形接続。「居」は連用形。"},
 {no:"24-1", src:"神戸親和女子大", c:"◎", body:"「物語もとめて見せよ、物語もとめて見せよ」と、母を【せむれ】ば、",
  q:"傍線部の語の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下二段活用"], a:4,
  why:"「責む（せむ）」はマ行下二段活用。"},
 {no:"24-2", src:"神戸親和女子大", c:"◎", body:"「物語もとめて見せよ、物語もとめて見せよ」と、母を【せむれ】ば、",
  q:"傍線部の語の活用形を選べ。", opts:["未然形","連用形","連体形","已然形"], a:4,
  why:"「ば」に続いて順接の確定条件を表す已然形。"},
 {no:"25", src:"青山学院大", c:"◎", body:"あまた年【経】ぬれば、いよいよ頭の雪積もり、面の波も畳みて、いとど見まうくなりゆく鏡の影も、我ながらうとましければ、",
  q:"傍線部の語の活用の種類と活用形を選べ。",
  opts:["四段活用・未然形","四段活用・連用形","下二段活用・未然形","下二段活用・連用形","ラ行変格活用・未然形"], a:4,
  why:"「経（ふ）」はハ行下二段。完了「ぬ」は連用形接続なので連用形「経」。"},
 {no:"26a-1", src:"國學院大", c:"◎", body:"ａ　今は昔、京にありける雑色男の妻、夕暮れ方に暗くなるほどに、要事ありて大路に出でたりけるが、やや久しく【帰り来】ざりければ、\nｂ　夫、「など遅くは来るならむ」と怪しく思ひて【居】たりけるほどに、妻入り来たり。",
  q:"ａの傍線部の活用の行を選べ。", opts:["ア行","カ行","ハ行","ヤ行","ラ行","ワ行"], a:2,
  why:"「来（く）」はカ行。"},
 {no:"26a-2", src:"國學院大", c:"◎", body:"ａ　今は昔、京にありける雑色男の妻、夕暮れ方に暗くなるほどに、要事ありて大路に出でたりけるが、やや久しく【帰り来】ざりければ、\nｂ　夫、「など遅くは来るならむ」と怪しく思ひて【居】たりけるほどに、妻入り来たり。",
  q:"ａの傍線部の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:6,
  why:"「来」はカ行変格活用。"},
 {no:"26a-3", src:"國學院大", c:"◎", body:"ａ　今は昔、京にありける雑色男の妻、夕暮れ方に暗くなるほどに、要事ありて大路に出でたりけるが、やや久しく【帰り来】ざりければ、\nｂ　夫、「など遅くは来るならむ」と怪しく思ひて【居】たりけるほどに、妻入り来たり。",
  q:"ａの傍線部の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:1,
  why:"打消「ず（ざり）」は未然形接続。カ変の未然形は「こ」。"},
 {no:"26b-1", src:"國學院大", c:"◎", body:"ａ　今は昔、京にありける雑色男の妻、夕暮れ方に暗くなるほどに、要事ありて大路に出でたりけるが、やや久しく帰り来ざりければ、\nｂ　夫、「など遅くは来るならむ」と怪しく思ひて【居】たりけるほどに、妻入り来たり。",
  q:"ｂの傍線部の活用の行を選べ。", opts:["ア行","カ行","ハ行","ヤ行","ラ行","ワ行"], a:6,
  why:"「居る（ゐる）」はワ行。"},
 {no:"26b-2", src:"國學院大", c:"◎", body:"ａ　今は昔、京にありける雑色男の妻、夕暮れ方に暗くなるほどに、要事ありて大路に出でたりけるが、やや久しく帰り来ざりければ、\nｂ　夫、「など遅くは来るならむ」と怪しく思ひて【居】たりけるほどに、妻入り来たり。",
  q:"ｂの傍線部の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:2,
  why:"「居る」はワ行上一段活用。"},
 {no:"26b-3", src:"國學院大", c:"◎", body:"ａ　今は昔、京にありける雑色男の妻、夕暮れ方に暗くなるほどに、要事ありて大路に出でたりけるが、やや久しく帰り来ざりければ、\nｂ　夫、「など遅くは来るならむ」と怪しく思ひて【居】たりけるほどに、妻入り来たり。",
  q:"ｂの傍線部の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:2,
  why:"存続「たり」は連用形接続。"},
 {no:"27a-1", src:"國學院大", c:"◎", body:"・前に【据ゑ】たてまつりたまいて、\n・涙の【落つ】べかめれば、",
  q:"「据ゑ」の活用の行を選べ。", opts:["ア行","サ行","タ行","ヤ行","ラ行","ワ行"], a:6,
  why:"「据う（すう）」はワ行。"},
 {no:"27a-2", src:"國學院大", c:"◎", body:"・前に【据ゑ】たてまつりたまいて、\n・涙の【落つ】べかめれば、",
  q:"「据ゑ」の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:5,
  why:"「据う」はワ行下二段活用。"},
 {no:"27a-3", src:"國學院大", c:"◎", body:"・前に【据ゑ】たてまつりたまいて、\n・涙の【落つ】べかめれば、",
  q:"「据ゑ」の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:2,
  why:"補助動詞「たてまつる」に続く連用形。"},
 {no:"27b-1", src:"國學院大", c:"◎", body:"・前に据ゑたてまつりたまいて、\n・涙の【落つ】べかめれば、",
  q:"「落つ」の活用の行を選べ。", opts:["ア行","サ行","タ行","ヤ行","ラ行","ワ行"], a:3,
  why:"「落つ」はタ行。"},
 {no:"27b-2", src:"國學院大", c:"◎", body:"・前に据ゑたてまつりたまいて、\n・涙の【落つ】べかめれば、",
  q:"「落つ」の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:3,
  why:"「落つ」はタ行上二段活用。"},
 {no:"27b-3", src:"國學院大", c:"◎", body:"・前に据ゑたてまつりたまいて、\n・涙の【落つ】べかめれば、",
  q:"「落つ」の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:3,
  why:"「べし」は終止形接続。"},
 {no:"29-1", src:"國學院大", c:"◎", body:"桐壺更衣の御腹の源氏の光る君こそ、朝廷の御かしこまりにて、須磨の浦に【ものし】たまふなれ。",
  q:"傍線部の活用の行を選べ。", opts:["カ行","サ行","タ行","ハ行","マ行","ラ行"], a:2,
  why:"「ものす」はサ行。"},
 {no:"29-2", src:"國學院大", c:"◎", body:"桐壺更衣の御腹の源氏の光る君こそ、朝廷の御かしこまりにて、須磨の浦に【ものし】たまふなれ。",
  q:"傍線部の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:6,
  why:"「ものす」はサ行変格活用。"},
 {no:"29-3", src:"國學院大", c:"◎", body:"桐壺更衣の御腹の源氏の光る君こそ、朝廷の御かしこまりにて、須磨の浦に【ものし】たまふなれ。",
  q:"傍線部の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:2,
  why:"補助動詞「たまふ」に続く連用形。"},
 {no:"30-1", src:"二松學舎大", conv:true, c:"◎", body:"御曹司はまた身を包み給ひければ、辺りに目をも【放た】れず。",
  q:"傍線部の活用の行を選べ。", opts:["ハ行","マ行","タ行","ラ行"], a:3,
  why:"「放つ」はタ行。"},
 {no:"30-2", src:"二松學舎大", conv:true, c:"◎", body:"御曹司はまた身を包み給ひければ、辺りに目をも【放た】れず。",
  q:"傍線部の活用の種類を選べ。", opts:["四段活用","上二段活用","下二段活用","変格活用"], a:1,
  why:"「放つ」はタ行四段活用。"},
 {no:"30-3", src:"二松學舎大", conv:true, c:"◎", body:"御曹司はまた身を包み給ひければ、辺りに目をも【放た】れず。",
  q:"傍線部の活用形を選べ。", opts:["未然形","連用形","終止形","連体形"], a:1,
  why:"助動詞「る（れ）」は未然形接続。"},
 {no:"31-1", src:"白百合女子大", conv:true, c:"◎", body:"しかるに、この僧、しかるべき所の請を【得】たりければ、喜びて行かんとするに、",
  q:"傍線部の活用の行を選べ。", opts:["ア行","ヤ行","ワ行","ラ行"], a:1,
  why:"「得（う）」はア行。ア行に活用する動詞は「得」とその複合語のみ。"},
 {no:"31-2", src:"白百合女子大", conv:true, c:"◎", body:"しかるに、この僧、しかるべき所の請を【得】たりければ、喜びて行かんとするに、",
  q:"傍線部の活用の種類を選べ。", opts:["四段活用","上一段活用","下一段活用","下二段活用"], a:4,
  why:"「得」はア行下二段活用。"},
 {no:"31-3", src:"白百合女子大", conv:true, c:"◎", body:"しかるに、この僧、しかるべき所の請を【得】たりければ、喜びて行かんとするに、",
  q:"傍線部の活用形を選べ。", opts:["未然形","連用形","終止形","連体形"], a:2,
  why:"完了「たり」は連用形接続。"},
 {no:"40-1", src:"國學院大", c:"◎", body:"思し出でたる御気色浅からず【見ゆる】を、",
  q:"傍線部の活用の行を選べ。", opts:["カ行","サ行","タ行","マ行","ヤ行","ラ行"], a:5,
  why:"「見ゆ」はヤ行。"},
 {no:"40-2", src:"國學院大", c:"◎", body:"思し出でたる御気色浅からず【見ゆる】を、",
  q:"傍線部の活用の種類を選べ。", opts:["四段活用","上一段活用","上二段活用","下一段活用","下二段活用","変格活用"], a:5,
  why:"「見ゆ」はヤ行下二段活用。"},
 {no:"40-3", src:"國學院大", c:"◎", body:"思し出でたる御気色浅からず【見ゆる】を、",
  q:"傍線部の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4,
  why:"格助詞「を」に続く連体形。"}
]},
{g:"語形・終止形", items:[
 {no:"7", src:"明治大", conv:true, c:"◎", body:"「…」と【告ぐ】人ありければ、",
  q:"傍線部の語を適切な語形に改めたものを選べ。", opts:["告げ","告ぐる","告ぐれ","告げよ"], a:2,
  why:"体言「人」に続くので連体形。下二段「告ぐ」の連体形は「告ぐる」。"},
 {no:"8-1", src:"相模女子大", conv:true, c:"◎", body:"ａ　いかで【試み】むと思すほどに、十二歳にてかうぶりしつ。\nｂ　校書殿にて日高く題を賜ひて、かたく【問は】る。\nｃ　【同じく】作れる対策の、思ふままに答へたる対策の文ども、おもしろく興ありて、\nｄ　そのほど、俊蔭がかたちの【清らに】、才のかしこきこと、さらにたとふべきかたなし。",
  q:"ａの傍線部の終止形を選べ。", opts:["試む","試みる","試みらる","試みず"], a:2,
  why:"マ行上一段「試みる」。"},
 {no:"8-2", src:"相模女子大", conv:true, c:"◎", body:"ａ　いかで【試み】むと思すほどに、十二歳にてかうぶりしつ。\nｂ　校書殿にて日高く題を賜ひて、かたく【問は】る。\nｃ　【同じく】作れる対策の、思ふままに答へたる対策の文ども、おもしろく興ありて、\nｄ　そのほど、俊蔭がかたちの【清らに】、才のかしこきこと、さらにたとふべきかたなし。",
  q:"ｂの傍線部の終止形を選べ。", opts:["問ふ","問はる","問ひ","問へ"], a:1,
  why:"ハ行四段「問ふ」の未然形。"},
 {no:"8-3", src:"相模女子大", conv:true, c:"◎", body:"ａ　いかで【試み】むと思すほどに、十二歳にてかうぶりしつ。\nｂ　校書殿にて日高く題を賜ひて、かたく【問は】る。\nｃ　【同じく】作れる対策の、思ふままに答へたる対策の文ども、おもしろく興ありて、\nｄ　そのほど、俊蔭がかたちの【清らに】、才のかしこきこと、さらにたとふべきかたなし。",
  q:"ｃの傍線部の終止形を選べ。", opts:["同じ","同じく","同じき","同ず"], a:1,
  why:"シク活用形容詞「同じ」の連用形。"},
 {no:"8-4", src:"相模女子大", conv:true, c:"◎", body:"ａ　いかで【試み】むと思すほどに、十二歳にてかうぶりしつ。\nｂ　校書殿にて日高く題を賜ひて、かたく【問は】る。\nｃ　【同じく】作れる対策の、思ふままに答へたる対策の文ども、おもしろく興ありて、\nｄ　そのほど、俊蔭がかたちの【清らに】、才のかしこきこと、さらにたとふべきかたなし。",
  q:"ｄの傍線部の終止形を選べ。", opts:["清らなり","清らかなり","清らたり","清し"], a:1,
  why:"ナリ活用形容動詞「清らなり」の連用形。"},
 {no:"9-1", src:"名城大", conv:true, c:"◎", body:"ａ　我も食ひ、人にもよくよく食はせて【寝】にけり。\nｂ　つとめて、持仏堂にて、観音持ち奉りたりけるを、見奉らんとて、帳立て、【据ゑ】参らせたりけるを、帷子引き開けて見参らんとす。",
  q:"ａの傍線部の終止形をひらがなで示したものを選べ。", opts:["ぬ","ぬる","ね","ねる"], a:1,
  why:"ナ行下二段「寝（ぬ）」。完了「ぬ」に続く連用形「寝（ね）」。"},
 {no:"9-2", src:"名城大", conv:true, c:"◎", body:"ａ　我も食ひ、人にもよくよく食はせて【寝】にけり。\nｂ　つとめて、持仏堂にて、観音持ち奉りたりけるを、見奉らんとて、帳立て、【据ゑ】参らせたりけるを、帷子引き開けて見参らんとす。",
  q:"ｂの傍線部の終止形をひらがなで示したものを選べ。", opts:["すう","すゑる","すゆ","す"], a:1,
  why:"ワ行下二段「据う（すう）」。"},
 {no:"11", src:"神戸女学院大", c:"◎", body:"よに貧しくわりなくてせんかたなかりけれど、ふみを読みものをならふこと［　おこたる　］ず、そのひまにはたき木をこりて、世をわたるはかりごとをしけり。",
  q:"［　］内の語について、本文で用いる活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:1,
  why:"打消「ず」は未然形接続。「おこたら（ず）」となる。"},
 {no:"12", src:"法政大", c:"◎", body:"これらは、さまこそ【かはれ】ども、みなものに耐へ忍ぶるたぐひなり。",
  q:"傍線部の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:5,
  why:"接続助詞「ども」は已然形接続。係助詞「こそ」の結びでもある。"},
 {no:"21-1", src:"福岡大", conv:true, c:"◎", body:"北の陣に小山をつかせ、はじ、かへでのいろうつくしうもみぢたるを【植ゑ】させて、",
  q:"傍線部の活用の行を選べ。", opts:["ア行","ヤ行","ワ行","ハ行"], a:3,
  why:"「植う（うう）」はワ行。"},
 {no:"21-2", src:"福岡大", conv:true, c:"◎", body:"北の陣に小山をつかせ、はじ、かへでのいろうつくしうもみぢたるを【植ゑ】させて、",
  q:"傍線部の活用の種類を選べ。", opts:["四段活用","上二段活用","下二段活用","下一段活用"], a:3,
  why:"「植う」はワ行下二段活用。"},
 {no:"32", src:"学習院大", conv:true, c:"◎", body:"出でて行かばかくとも［　言ふ　］でうたてやな　藤追の女房の千福の藤四郎のもとも我知らばこそあらめ",
  q:"［　］内の語を適当な形に活用させたものを選べ。", opts:["言は","言ひ","言ふ","言へ"], a:1,
  why:"打消接続の接続助詞「で」は未然形接続。"},
 {no:"34", src:"福島大", conv:true, c:"◎", body:"これ、上の「かり」は苅の義にして下の「かり」は仮の義、あるいは、上の「さき」は崎の字にして下の「さき」は辛の義なり。かくのごとくにこそ［　重ぬ　］。",
  q:"［　］内の語を適当な形に活用させたものを選べ。", opts:["重ね","重ぬる","重ぬれ","重ねよ"], a:3,
  why:"係助詞「こそ」の結びで已然形。下二段「重ぬ」の已然形は「重ぬれ」。"}
]},
{g:"「来」の読み", items:[
 {no:"22", src:"日本大", c:"◎", body:"Ａ　すべてこのごろは、うちしきり見ゆる人の、今宵もいみじからむ雨にさはらで【来】たらむは、\nＢ　さて日ごろも見えず、おぼつかなくて過ごさむ人の、かかるをりにしも【来】むをば、\nＣ　もとのよすがなどもあれば、しげうしもえ【来】ぬを、",
  q:"傍線部の「来」の読み方の組み合わせを選べ。",
  opts:["Ａ：き　Ｂ：き　Ｃ：き","Ａ：き　Ｂ：き　Ｃ：こ","Ａ：き　Ｂ：こ　Ｃ：こ","Ａ：こ　Ｂ：こ　Ｃ：こ","Ａ：こ　Ｂ：こ　Ｃ：き","Ａ：こ　Ｂ：き　Ｃ：き","Ａ：こ　Ｂ：き　Ｃ：こ","Ａ：き　Ｂ：こ　Ｃ：き"], a:3,
  why:"Ａは完了「たり」に続く連用形「き」、Ｂは「む」に続く未然形「こ」、Ｃは打消「ぬ」に続く未然形「こ」。"},
 {no:"28", src:"日本大", c:"◎", body:"Ａ　うぐいすの人【来】と鳴くや\nＢ　今またもまゐり【来】む。」とていでぬ。\nＣ　たえずみづからも【来】とぶらひけり。",
  q:"傍線部の「来」の読み方の組み合わせを選べ。",
  opts:["Ａ：き　Ｂ：き　Ｃ：こ","Ａ：き　Ｂ：く　Ｃ：き","Ａ：く　Ｂ：き　Ｃ：く","Ａ：く　Ｂ：こ　Ｃ：き","Ａ：こ　Ｂ：こ　Ｃ：く","Ａ：こ　Ｂ：く　Ｃ：こ"], a:4,
  why:"Ａは引用の「と」に続く終止形「く」、Ｂは「む」に続く未然形「こ」、Ｃは下の動詞に続く連用形「き」。"},
 {no:"33-1", src:"立命館大", conv:true, c:"◎", body:"・（男は女に）「妻にして、具して、居たる所へ【来】」などいひて、\n・草、期もなく、持て【来】、食物など、さまざま持て来て置きたり。",
  q:"一つめの傍線部「来」の読み方を選べ。", opts:["き","く","こ","くる"], a:3,
  why:"女に呼びかける命令形。カ変の命令形は「こ（よ）」。"},
 {no:"33-2", src:"立命館大", conv:true, c:"◎", body:"・（男は女に）「妻にして、具して、居たる所へ【来】」などいひて、\n・草、期もなく、持て【来】、食物など、さまざま持て来て置きたり。",
  q:"二つめの傍線部「来」の読み方を選べ。", opts:["き","く","こ","くる"], a:1,
  why:"読点で文を中止する連用形「き」。"}
]},
{g:"形容詞・形容動詞", items:[
 {no:"35-1", src:"愛知大", conv:true, c:"◎", body:"ａ　「［　　　］牛の力かな」とて、その辺の人いひほめける。\nｂ　「［　　　］つる牛を失ひつる」と嘆く程に、河内前司が夢に見るやう、この佐大夫が来たりければ、\nｃ　この飴斑の御車牛の、力に強くて乗りて侍るに、［　　　］求めさせ給へば、",
  q:"ａの空欄に「いみじ」を活用させて入れたものを選べ。", opts:["いみじ","いみじき","いみじく","いみじかり"], a:2,
  why:"体言「牛」に続く連体形。"},
 {no:"35-2", src:"愛知大", conv:true, c:"◎", body:"ａ　「［　　　］牛の力かな」とて、その辺の人いひほめける。\nｂ　「［　　　］つる牛を失ひつる」と嘆く程に、河内前司が夢に見るやう、この佐大夫が来たりければ、\nｃ　この飴斑の御車牛の、力に強くて乗りて侍るに、［　　　］求めさせ給へば、",
  q:"ｂの空欄に「いみじ」を活用させて入れたものを選べ。", opts:["いみじ","いみじき","いみじく","いみじかり"], a:4,
  why:"完了「つ」は連用形接続。助動詞に続くのでカリ活用の連用形「いみじかり」。"},
 {no:"35-3", src:"愛知大", conv:true, c:"◎", body:"ａ　「［　　　］牛の力かな」とて、その辺の人いひほめける。\nｂ　「［　　　］つる牛を失ひつる」と嘆く程に、河内前司が夢に見るやう、この佐大夫が来たりければ、\nｃ　この飴斑の御車牛の、力に強くて乗りて侍るに、［　　　］求めさせ給へば、",
  q:"ｃの空欄に「いみじ」を活用させて入れたものを選べ。", opts:["いみじ","いみじき","いみじく","いみじかり"], a:3,
  why:"下の動詞「求め」にかかる連用形「いみじく（いみじう）」。"},
 {no:"37-1", src:"東洋大", c:"◎", body:"ａ　さしも【くまなき】空なれど、主上は御涙にくもりつつ、月の光もおぼろにぞ御覧ぜられける。\nｂ　やや深更に及んで、「人やある、人やある」と召されけれども、御いらへ申す者も【なし】。\nｃ　「仲国」と御いらへ申したれば、「【ちかう】参れ。仰せ下さるべき事あり」\nｄ　【むなしう】帰り参りたらんは、なかなか参らざらんよりあしかるべし。",
  q:"ａの傍線部の活用の種類と活用形を選べ。",
  opts:["形容詞ク活用の終止形","形容詞ク活用の連用形","形容詞ク活用の連体形","形容詞ク活用の已然形","形容詞シク活用の連体形","形容詞シク活用の終止形","形容詞シク活用の連用形","形容詞シク活用の已然形"], a:3,
  why:"「くまなし」はク活用。体言「空」に続く連体形。"},
 {no:"37-2", src:"東洋大", c:"◎", body:"ａ　さしも【くまなき】空なれど、主上は御涙にくもりつつ、月の光もおぼろにぞ御覧ぜられける。\nｂ　やや深更に及んで、「人やある、人やある」と召されけれども、御いらへ申す者も【なし】。\nｃ　「仲国」と御いらへ申したれば、「【ちかう】参れ。仰せ下さるべき事あり」\nｄ　【むなしう】帰り参りたらんは、なかなか参らざらんよりあしかるべし。",
  q:"ｂの傍線部の活用の種類と活用形を選べ。",
  opts:["形容詞ク活用の終止形","形容詞ク活用の連用形","形容詞ク活用の連体形","形容詞ク活用の已然形","形容詞シク活用の連体形","形容詞シク活用の終止形","形容詞シク活用の連用形","形容詞シク活用の已然形"], a:1,
  why:"「なし」はク活用。文末で言い切る終止形。"},
 {no:"37-3", src:"東洋大", c:"◎", body:"ａ　さしも【くまなき】空なれど、主上は御涙にくもりつつ、月の光もおぼろにぞ御覧ぜられける。\nｂ　やや深更に及んで、「人やある、人やある」と召されけれども、御いらへ申す者も【なし】。\nｃ　「仲国」と御いらへ申したれば、「【ちかう】参れ。仰せ下さるべき事あり」\nｄ　【むなしう】帰り参りたらんは、なかなか参らざらんよりあしかるべし。",
  q:"ｃの傍線部の活用の種類と活用形を選べ。",
  opts:["形容詞ク活用の終止形","形容詞ク活用の連用形","形容詞ク活用の連体形","形容詞ク活用の已然形","形容詞シク活用の連体形","形容詞シク活用の終止形","形容詞シク活用の連用形","形容詞シク活用の已然形"], a:2,
  why:"「近し」はク活用。連用形「近く」のウ音便「ちかう」。"},
 {no:"37-4", src:"東洋大", c:"◎", body:"ａ　さしも【くまなき】空なれど、主上は御涙にくもりつつ、月の光もおぼろにぞ御覧ぜられける。\nｂ　やや深更に及んで、「人やある、人やある」と召されけれども、御いらへ申す者も【なし】。\nｃ　「仲国」と御いらへ申したれば、「【ちかう】参れ。仰せ下さるべき事あり」\nｄ　【むなしう】帰り参りたらんは、なかなか参らざらんよりあしかるべし。",
  q:"ｄの傍線部の活用の種類と活用形を選べ。",
  opts:["形容詞ク活用の終止形","形容詞ク活用の連用形","形容詞ク活用の連体形","形容詞ク活用の已然形","形容詞シク活用の連体形","形容詞シク活用の終止形","形容詞シク活用の連用形","形容詞シク活用の已然形"], a:7,
  why:"「むなし」はシク活用。連用形「むなしく」のウ音便「むなしう」。"},
 {no:"38-1", src:"甲南大", conv:true, c:"◎", body:"されば、歌を心うることは、よむよりは大事なり。その深き心を知らずして、深き心をよまむこと【かたかる】べしといへども、",
  q:"傍線部の品詞を選べ。", opts:["形容詞","形容動詞","動詞","助動詞"], a:1,
  why:"「かたし」はク活用形容詞。「かたかる」はそのカリ活用。"},
 {no:"38-2", src:"甲南大", conv:true, c:"◎", body:"されば、歌を心うることは、よむよりは大事なり。その深き心を知らずして、深き心をよまむこと【かたかる】べしといへども、",
  q:"傍線部の活用形を選べ。", opts:["連用形","終止形","連体形","已然形"], a:3,
  why:"カリ活用は助動詞に続くための形で、「べし」に続くのは連体形「かたかる」。"},
 {no:"39a-1", src:"琉球大", conv:true, c:"◎", body:"ａ　ある地頭の家の前栽の桜の花を、一枝折りて逃げけるを、あるじ見つけて、「あの法師を【捕らへよ】」と、",
  q:"傍線部の基本形（終止形）を選べ。", opts:["捕らふ","捕る","捕らゆ","捕らへる"], a:1,
  why:"ハ行下二段「捕らふ」。"},
 {no:"39a-2", src:"琉球大", conv:true, c:"◎", body:"ａ　ある地頭の家の前栽の桜の花を、一枝折りて逃げけるを、あるじ見つけて、「あの法師を【捕らへよ】」と、",
  q:"傍線部の活用の種類を選べ。",
  opts:["四段活用","下一段活用","下二段活用","ラ行変格活用","ナ行変格活用","ナリ活用","タリ活用","ク活用","シク活用"], a:3,
  why:"「捕らふ」は下二段活用。"},
 {no:"39a-3", src:"琉球大", conv:true, c:"◎", body:"ａ　ある地頭の家の前栽の桜の花を、一枝折りて逃げけるを、あるじ見つけて、「あの法師を【捕らへよ】」と、",
  q:"傍線部の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:6,
  why:"「捕らへよ」は命令形。"},
 {no:"39b-1", src:"琉球大", conv:true, c:"◎", body:"ｂ　禅師、不詳にあひて、せむ方【なかり】ければ、「殿に、かく申したまへ」とて、",
  q:"傍線部の基本形（終止形）を選べ。", opts:["なし","なかり","なる","なす"], a:1,
  why:"ク活用形容詞「なし」のカリ活用。"},
 {no:"39b-2", src:"琉球大", conv:true, c:"◎", body:"ｂ　禅師、不詳にあひて、せむ方【なかり】ければ、「殿に、かく申したまへ」とて、",
  q:"傍線部の活用の種類を選べ。",
  opts:["四段活用","下一段活用","下二段活用","ラ行変格活用","ナ行変格活用","ナリ活用","タリ活用","ク活用","シク活用"], a:8,
  why:"「なし」はク活用。"},
 {no:"39b-3", src:"琉球大", conv:true, c:"◎", body:"ｂ　禅師、不詳にあひて、せむ方【なかり】ければ、「殿に、かく申したまへ」とて、",
  q:"傍線部の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:2,
  why:"過去「けり」は連用形接続。"},
 {no:"39c-1", src:"琉球大", conv:true, c:"◎", body:"ｃ　かの禅師、初めて修行せむとて、同行一人具して都を出でて、広州のある里に行き暮れて宿借るに、すべて貸さざりければせむ方なくて、ある小屋の【あやしげなる】に立ち寄りて、日も暮れにければ、",
  q:"傍線部の基本形（終止形）を選べ。", opts:["あやしげなり","あやし","あやしがる","あやしげたり"], a:1,
  why:"ナリ活用形容動詞「あやしげなり」。"},
 {no:"39c-2", src:"琉球大", conv:true, c:"◎", body:"ｃ　かの禅師、初めて修行せむとて、同行一人具して都を出でて、広州のある里に行き暮れて宿借るに、すべて貸さざりければせむ方なくて、ある小屋の【あやしげなる】に立ち寄りて、日も暮れにければ、",
  q:"傍線部の活用の種類を選べ。",
  opts:["四段活用","下一段活用","下二段活用","ラ行変格活用","ナ行変格活用","ナリ活用","タリ活用","ク活用","シク活用"], a:6,
  why:"「あやしげなり」はナリ活用。"},
 {no:"39c-3", src:"琉球大", conv:true, c:"◎", body:"ｃ　かの禅師、初めて修行せむとて、同行一人具して都を出でて、広州のある里に行き暮れて宿借るに、すべて貸さざりければせむ方なくて、ある小屋の【あやしげなる】に立ち寄りて、日も暮れにければ、",
  q:"傍線部の活用形を選べ。", opts:["未然形","連用形","終止形","連体形","已然形","命令形"], a:4,
  why:"体言を省いて格助詞「に」に続く連体形（準体法）。"},
 {no:"41-1", src:"宮崎大", conv:true, c:"◎", body:"辰巳より引き回し、青山【峨々と】岐に聳え、経路松柏生茂りたり。",
  q:"傍線部の品詞を選べ。", opts:["形容動詞","形容詞","副詞","動詞"], a:1,
  why:"タリ活用形容動詞。漢語＋「たり」の型。"},
 {no:"41-2", src:"宮崎大", conv:true, c:"◎", body:"辰巳より引き回し、青山【峨々と】岐に聳え、経路松柏生茂りたり。",
  q:"傍線部の終止形を選べ。", opts:["峨々たり","峨々なり","峨々と","峨々たる"], a:1,
  why:"タリ活用の連用形「峨々と」。終止形は「峨々たり」。"},
 {no:"42", src:"青山学院大", c:"○", body:"その善いかに【大きなり】とも、",
  q:"傍線部の文法的説明として適切なものを選べ。",
  opts:["形容動詞「大きなり」の終止形","形容詞「大きい」の語幹＋動詞「なる」の連用形","形容動詞「大きなり」の語幹＋断定の助動詞「なり」の終止形","形容動詞「大きなり」の連体形＋完了の助動詞「り」の連用形","形容詞「大きい」の語幹＋伝聞推定の助動詞「なり」の連用形"], a:1,
  why:"「とも」は終止形接続。ナリ活用形容動詞「大きなり」の終止形。"}
]},
{g:"総合演習", items:[
 {no:"43-1", src:"総合①", conv:true, c:"◎", body:"いにしへの人の《植う》けむ杉の枝に霞たなびく春は《来》ぬらし。",
  q:"「植う」の活用の行と種類を選べ。", opts:["ワ行下二段活用","ハ行下二段活用","ア行下二段活用","ヤ行上二段活用"], a:1,
  why:"「植う」はワ行下二段活用。"},
 {no:"43-2", src:"総合①", conv:true, c:"◎", body:"いにしへの人の《植う》けむ杉の枝に霞たなびく春は《来》ぬらし。",
  q:"「植う」を適切な形に活用させたものを選べ。", opts:["植ゑ","植う","植うる","植ゑよ"], a:1,
  why:"過去推量「けむ」は連用形接続。"},
 {no:"43-3", src:"総合①", conv:true, c:"◎", body:"いにしへの人の《植う》けむ杉の枝に霞たなびく春は《来》ぬらし。",
  q:"「来」の活用の行と種類を選べ。", opts:["カ行変格活用","カ行四段活用","カ行上二段活用","ラ行変格活用"], a:1,
  why:"「来（く）」はカ行変格活用。"},
 {no:"43-4", src:"総合①", conv:true, c:"◎", body:"いにしへの人の《植う》けむ杉の枝に霞たなびく春は《来》ぬらし。",
  q:"「来」を適切な形に活用させたものをひらがなで選べ。", opts:["き","こ","く","くる"], a:1,
  why:"完了「ぬ」は連用形接続。カ変の連用形は「き」。"},
 {no:"44-1", src:"総合②", conv:true, c:"◎", body:"あはれ、いかで芋粥に《飽く》む。",
  q:"「飽く」の活用の行と種類を選べ。", opts:["カ行四段活用","カ行下二段活用","カ行上二段活用","カ行変格活用"], a:1,
  why:"「飽く」はカ行四段活用。"},
 {no:"44-2", src:"総合②", conv:true, c:"◎", body:"あはれ、いかで芋粥に《飽く》む。",
  q:"「飽く」を適切な形に活用させたものを選べ。", opts:["飽か","飽き","飽く","飽け"], a:1,
  why:"「む」は未然形接続。"},
 {no:"45-1", src:"総合③", conv:true, c:"◎", body:"気色ばみ《いますがり》とも、え《書き並ぶ》じや。",
  q:"「いますがり」の活用の行と種類を選べ。", opts:["ラ行変格活用","ラ行四段活用","ラ行下二段活用","サ行変格活用"], a:1,
  why:"「いますがり」はラ行変格活用。"},
 {no:"45-2", src:"総合③", conv:true, c:"◎", body:"気色ばみ《いますがり》とも、え《書き並ぶ》じや。",
  q:"「いますがり」を適切な形に活用させたものを選べ。", opts:["いますがり","いますがら","いますがる","いますがれ"], a:1,
  why:"「とも」は終止形接続。ラ変の終止形は「いますがり」。"},
 {no:"45-3", src:"総合③", conv:true, c:"◎", body:"気色ばみ《いますがり》とも、え《書き並ぶ》じや。",
  q:"「書き並ぶ」の活用の行と種類を選べ。", opts:["バ行下二段活用","バ行四段活用","バ行上二段活用","マ行下二段活用"], a:1,
  why:"「並ぶ（下二段）」を含む複合動詞。バ行下二段活用。"},
 {no:"45-4", src:"総合③", conv:true, c:"◎", body:"気色ばみ《いますがり》とも、え《書き並ぶ》じや。",
  q:"「書き並ぶ」を適切な形に活用させたものを選べ。", opts:["書き並べ","書き並び","書き並ぶ","書き並ぶる"], a:1,
  why:"打消推量「じ」は未然形接続。"},
 {no:"46-1", src:"総合④", conv:true, c:"◎", body:"《なのめなり》際のさるべき人の使ひだにまれなる山陰に。",
  q:"「なのめなり」の品詞と活用の種類を選べ。", opts:["ナリ活用形容動詞","タリ活用形容動詞","ク活用形容詞","シク活用形容詞"], a:1,
  why:"「なのめなり」はナリ活用形容動詞。"},
 {no:"46-2", src:"総合④", conv:true, c:"◎", body:"《なのめなり》際のさるべき人の使ひだにまれなる山陰に。",
  q:"「なのめなり」を適切な形に活用させたものを選べ。", opts:["なのめなる","なのめに","なのめなり","なのめなれ"], a:1,
  why:"体言「際」に続く連体形。"},
 {no:"47-1", src:"総合⑤", conv:true, c:"◎", body:"《蹴る》割られ、腰ふみ折られて、をめきさけぶ者《おほし》けり。",
  q:"「蹴る」の活用の行と種類を選べ。", opts:["カ行下一段活用","カ行四段活用","カ行下二段活用","サ行変格活用"], a:1,
  why:"「蹴る」は古語で唯一の下一段活用（カ行）。"},
 {no:"47-2", src:"総合⑤", conv:true, c:"◎", body:"《蹴る》割られ、腰ふみ折られて、をめきさけぶ者《おほし》けり。",
  q:"「蹴る」を適切な形に活用させたものを選べ。", opts:["蹴","蹴る","蹴れ","蹴よ"], a:1,
  why:"下の「割られ」に続く連用形。下一段の連用形は「蹴（け）」。"},
 {no:"47-3", src:"総合⑤", conv:true, c:"◎", body:"《蹴る》割られ、腰ふみ折られて、をめきさけぶ者《おほし》けり。",
  q:"「おほし」の品詞と活用の種類を選べ。", opts:["ク活用形容詞","シク活用形容詞","ナリ活用形容動詞","ラ行四段動詞"], a:1,
  why:"「おほし」はク活用形容詞。"},
 {no:"47-4", src:"総合⑤", conv:true, c:"◎", body:"《蹴る》割られ、腰ふみ折られて、をめきさけぶ者《おほし》けり。",
  q:"「おほし」を適切な形に活用させたものを選べ。", opts:["おほかり","おほく","おほき","おほけれ"], a:1,
  why:"「けり」は連用形接続。助動詞に続くのでカリ活用「おほかり」。"},
 {no:"48-1", src:"総合⑥", conv:true, c:"◎", body:"さらに、潮に《濡る》たる衣だに脱ぎかへなでなむ、こち《まうでく》つる。",
  q:"「濡る」の活用の行と種類を選べ。", opts:["ラ行下二段活用","ラ行四段活用","ラ行上二段活用","ナ行下二段活用"], a:1,
  why:"「濡る」はラ行下二段活用。"},
 {no:"48-2", src:"総合⑥", conv:true, c:"◎", body:"さらに、潮に《濡る》たる衣だに脱ぎかへなでなむ、こち《まうでく》つる。",
  q:"「濡る」を適切な形に活用させたものを選べ。", opts:["濡れ","濡る","濡るる","濡ら"], a:1,
  why:"存続「たり」は連用形接続。"},
 {no:"48-3", src:"総合⑥", conv:true, c:"◎", body:"さらに、潮に《濡る》たる衣だに脱ぎかへなでなむ、こち《まうでく》つる。",
  q:"「まうでく」の活用の行と種類を選べ。", opts:["カ行変格活用","カ行四段活用","ダ行下二段活用","サ行変格活用"], a:1,
  why:"「まうで来」は「来」を含む複合動詞でカ行変格活用。"},
 {no:"48-4", src:"総合⑥", conv:true, c:"◎", body:"さらに、潮に《濡る》たる衣だに脱ぎかへなでなむ、こち《まうでく》つる。",
  q:"「まうでく」を適切な形に活用させたものを選べ。", opts:["まうで来（き）","まうで来（こ）","まうで来（く）","まうで来る（くる）"], a:1,
  why:"完了「つ」は連用形接続。カ変の連用形は「き」。"},
 {no:"49-1", src:"総合⑦", conv:true, c:"◎", body:"世に《知る》ず聡うかしこく《おはす》ば、あまり恐ろしきまで御覧ず。",
  q:"「知る」の活用の行と種類を選べ。", opts:["ラ行四段活用","ラ行下二段活用","ラ行変格活用","サ行四段活用"], a:1,
  why:"「知る」はラ行四段活用。"},
 {no:"49-2", src:"総合⑦", conv:true, c:"◎", body:"世に《知る》ず聡うかしこく《おはす》ば、あまり恐ろしきまで御覧ず。",
  q:"「知る」を適切な形に活用させたものを選べ。", opts:["知ら","知り","知る","知れ"], a:1,
  why:"打消「ず」は未然形接続。"},
 {no:"49-3", src:"総合⑦", conv:true, c:"◎", body:"世に《知る》ず聡うかしこく《おはす》ば、あまり恐ろしきまで御覧ず。",
  q:"「おはす」の活用の行と種類を選べ。", opts:["サ行変格活用","サ行四段活用","ラ行変格活用","サ行下二段活用"], a:1,
  why:"「おはす」はサ行変格活用。"},
 {no:"49-4", src:"総合⑦", conv:true, c:"○", body:"世に《知る》ず聡うかしこく《おはす》ば、あまり恐ろしきまで御覧ず。",
  q:"「おはす」を適切な形に活用させたものを選べ。", opts:["おはすれ","おはせ","おはし","おはす"], a:1,
  why:"「世に類なく聡明でいらっしゃるので」と順接の確定条件で読めるので已然形「おはすれ」。仮定条件と取れば未然形「おはせ」も成り立つ。"},
 {no:"50", src:"総合⑧", conv:true, c:"◎", body:"家の前に【ゐ】たる【い】ぬを【ゐ】て、水鳥を【い】て、【い】ぬ。",
  q:"傍線部に注意した現代語訳として最も適当なものを選べ。",
  opts:["家の前にいる犬を連れて、水鳥を射て、立ち去った。","家の前で寝ている犬を追って、水鳥を追いかけて、眠ってしまった。","家の前にいる犬に、水鳥のことを言って聞かせて、去って行った。","家の前に座っている犬を家に入れて、水鳥も入れて、出て行った。"], a:1,
  why:"「ゐたる」は「居る」、「いぬ」は「犬」、「ゐて」は「率て（連れて）」、「いて」は「射て」、末尾の「いぬ」はナ変「往ぬ（立ち去る）」。"}
]}
];

/* 用言の活用表：例語は仮名で示し、語幹を含めた形でも活用語尾だけでも正解とする */
const YGT = [
{g:"動詞の活用表", units:[
 {name:"四段活用", kata:"例　書く（かく）",
  conj:[["かか","か"],["かき","き"],["かく","く"],["かく","く"],["かけ","け"],["かけ","け"]]},
 {name:"上一段活用", kata:"例　見る（みる）",
  conj:[["み"],["み"],["みる"],["みる"],["みれ"],["みよ"]]},
 {name:"上二段活用", kata:"例　起く（おく）",
  conj:[["おき","き"],["おき","き"],["おく","く"],["おくる","くる"],["おくれ","くれ"],["おきよ","きよ"]]},
 {name:"下一段活用", kata:"例　蹴る（ける）",
  conj:[["け"],["け"],["ける"],["ける"],["けれ"],["けよ"]]},
 {name:"下二段活用", kata:"例　受く（うく）",
  conj:[["うけ","け"],["うけ","け"],["うく","く"],["うくる","くる"],["うくれ","くれ"],["うけよ","けよ"]]},
 {name:"カ行変格活用", kata:"例　来（く）",
  conj:[["こ"],["き"],["く"],["くる"],["くれ"],["こ","こよ"]]},
 {name:"サ行変格活用", kata:"例　す",
  conj:[["せ"],["し"],["す"],["する"],["すれ"],["せよ"]]},
 {name:"ナ行変格活用", kata:"例　死ぬ（しぬ）",
  conj:[["しな","な"],["しに","に"],["しぬ","ぬ"],["しぬる","ぬる"],["しぬれ","ぬれ"],["しね","ね"]]},
 {name:"ラ行変格活用", kata:"例　あり",
  conj:[["あら","ら"],["あり","り"],["あり","り"],["ある","る"],["あれ","れ"],["あれ","れ"]]}
]},
{g:"形容詞・形容動詞の活用表", units:[
  {name:"形容詞ク活用", kata:"例　なし",
  conj2:[[["なから","から"],["なく","く"]],[["なかり","かり"],["なく","く"]],[["○"],["なし","し"]],[["なかる","かる"],["なき","き"]],[["○"],["なけれ","けれ"]],[["なかれ","かれ"],["○"]]]},
 {name:"形容詞シク活用", kata:"例　うつくし",
  conj2:[[["うつくしから","しから"],["うつくしく","しく"]],[["うつくしかり","しかり"],["うつくしく","しく"]],[["○"],["うつくし","し"]],[["うつくしかる","しかる"],["うつくしき","しき"]],[["○"],["うつくしけれ","しけれ"]],[["うつくしかれ","しかれ"],["○"]]]},
{name:"形容動詞ナリ活用", kata:"例　静かなり（しづかなり）",
  conj:[["しづかなら","なら"],["しづかなり","しづかに","なり","に"],["しづかなり","なり"],
        ["しづかなる","なる"],["しづかなれ","なれ"],["しづかなれ","なれ"]]},
 {name:"形容動詞タリ活用", kata:"例　堂々たり（だうだうたり）",
  conj:[["だうだうたら","たら"],["だうだうたり","だうだうと","たり","と"],["だうだうたり","たり"],
        ["だうだうたる","たる"],["だうだうたれ","たれ"],["だうだうたれ","たれ"]]}
]}
];

const YGQ = YG.map(g => ({g:g.g, qs:mergeParts(g.items)}));
const YG_ALL = [];
YGQ.forEach(g => g.qs.forEach(q => YG_ALL.push({g:g.g, d:q})));

/* ==================== 百人一首の用言（51〜100番） ==================== */
/* p：【】＝出題する用言（出現順）　w：[本文の形, 終止形, 品詞, 行(形容詞・形容動詞は""), 活用形, 活用の種類, 補足] */
const HK = [
{n:51, a:"藤原実方朝臣", p:"かくとだに　えやはいぶきの　さしも草　さしも【知ら】じな　【燃ゆる】思ひを", w:[
 ["知ら","知る","動詞","ラ","未然形","四段","打消推量「じ」は未然形接続。"],
 ["燃ゆる","燃ゆ","動詞","ヤ","連体形","下二段","下の名詞「思ひ」に連なる。ア行と誤らぬこと。"]]},
{n:52, a:"藤原道信朝臣", p:"【明け】ぬれば　【暮るる】ものとは　【知り】ながら　なほ【恨めしき】　朝ぼらけかな", w:[
 ["明け","明く","動詞","カ","連用形","下二段","完了「ぬ」は連用形接続。"],
 ["暮るる","暮る","動詞","ラ","連体形","下二段","名詞「もの」に連なる。"],
 ["知り","知る","動詞","ラ","連用形","四段","接続助詞「ながら」は連用形接続。"],
 ["恨めしき","恨めし","形容詞","","連体形","シク活用","名詞「朝ぼらけ」に連なる。"]]},
{n:53, a:"右大将道綱母", p:"【嘆き】つつ　ひとり【寝る】夜の　【明くる】間は　いかに【久しき】　ものとかは【知る】", w:[
 ["嘆き","嘆く","動詞","カ","連用形","四段","接続助詞「つつ」は連用形接続。"],
 ["寝る","寝","動詞","ナ","連体形","下二段","「寝（ぬ）」はナ行下二段。名詞「夜」に連なる。"],
 ["明くる","明く","動詞","カ","連体形","下二段","名詞「間」に連なる。"],
 ["久しき","久し","形容詞","","連体形","シク活用","名詞「もの」に連なる。"],
 ["知る","知る","動詞","ラ","連体形","四段","係助詞「かは」の結びで連体形。"]]},
{n:54, a:"儀同三司母", p:"【忘れ】じの　行く末までは　【かたけれ】ば　今日を限りの　命ともがな", w:[
 ["忘れ","忘る","動詞","ラ","未然形","下二段","打消意志「じ」は未然形接続。"],
 ["かたけれ","かたし","形容詞","","已然形","ク活用","已然形＋「ば」で確定条件（〜ので）。"]]},
{n:55, a:"大納言公任", p:"滝の音は　【絶え】て【久しく】　【なり】ぬれど　名こそ【流れ】て　なほ【聞こえ】けれ", w:[
 ["絶え","絶ゆ","動詞","ヤ","連用形","下二段","接続助詞「て」は連用形接続。"],
 ["久しく","久し","形容詞","","連用形","シク活用","用言「なり」に連なる。"],
 ["なり","なる","動詞","ラ","連用形","四段","完了「ぬ」は連用形接続。"],
 ["流れ","流る","動詞","ラ","連用形","下二段","接続助詞「て」は連用形接続。"],
 ["聞こえ","聞こゆ","動詞","ヤ","連用形","下二段","過去「けり」は連用形接続（「こそ」の結びは「けれ」）。"]]},
{n:56, a:"和泉式部", p:"【あら】ざらむ　この世のほかの　思ひ出に　いまひとたびの　【逢ふ】こともがな", w:[
 ["あら","あり","動詞","ラ","未然形","ラ行変格","打消「ず」は未然形接続。"],
 ["逢ふ","逢ふ","動詞","ハ","連体形","四段","名詞「こと」に連なる。"]]},
{n:57, a:"紫式部", p:"【めぐり逢ひ】て　【見】しやそれとも　【わか】ぬ間に　【雲隠れ】にし　夜半の月かな", w:[
 ["めぐり逢ひ","めぐり逢ふ","動詞","ハ","連用形","四段","複合動詞で一語。接続助詞「て」は連用形接続。"],
 ["見","見る","動詞","マ","連用形","上一段","過去「き」（連体形「し」）は連用形接続。"],
 ["わか","分く","動詞","カ","未然形","四段","打消「ず」（連体形「ぬ」）は未然形接続。"],
 ["雲隠れ","雲隠る","動詞","ラ","連用形","下二段","複合動詞で一語。完了「ぬ」（連用形「に」）は連用形接続。"]]},
{n:58, a:"大弐三位", p:"有馬山　猪名の笹原　風【吹け】ば　いでそよ人を　【忘れ】やは【する】", w:[
 ["吹け","吹く","動詞","カ","已然形","四段","已然形＋「ば」で確定条件。"],
 ["忘れ","忘る","動詞","ラ","連用形","下二段","「忘れ／やは／する」。係助詞をはさんで「す」に連なる連用形。"],
 ["する","す","動詞","サ","連体形","サ行変格","係助詞「やは」の結びで連体形。"]]},
{n:59, a:"赤染衛門", p:"【やすらは】で　【寝】なましものを　小夜【更け】て　【かたぶく】までの　月を【見】しかな", w:[
 ["やすらは","やすらふ","動詞","ハ","未然形","四段","打消の接続助詞「で」は未然形接続。"],
 ["寝","寝","動詞","ナ","連用形","下二段","完了「ぬ」（未然形「な」）は連用形接続。"],
 ["更け","更く","動詞","カ","連用形","下二段","接続助詞「て」は連用形接続。"],
 ["かたぶく","かたぶく","動詞","カ","連体形","四段","副助詞「まで」は連体形に付く。"],
 ["見","見る","動詞","マ","連用形","上一段","過去「き」（連体形「し」）は連用形接続。"]]},
{n:60, a:"小式部内侍", p:"大江山　いく野の道の　【遠けれ】ば　まだ【ふみ】も【み】ず　天の橋立", w:[
 ["遠けれ","遠し","形容詞","","已然形","ク活用","已然形＋「ば」で確定条件。"],
 ["ふみ","踏む","動詞","マ","連用形","四段","「文」との掛詞。係助詞「も」をはさんで「み」に連なる連用形。"],
 ["み","見る","動詞","マ","未然形","上一段","打消「ず」は未然形接続。"]]},
{n:61, a:"伊勢大輔", p:"いにしへの　奈良の都の　八重桜　けふ九重に　【にほひ】ぬるかな", w:[
 ["にほひ","にほふ","動詞","ハ","連用形","四段","完了「ぬ」（連体形「ぬる」）は連用形接続。"]]},
{n:62, a:"清少納言", p:"夜を【こめ】て　鳥のそら音は　【はかる】とも　よに逢坂の　関は【ゆるさ】じ", w:[
 ["こめ","こむ","動詞","マ","連用形","下二段","接続助詞「て」は連用形接続。"],
 ["はかる","はかる","動詞","ラ","終止形","四段","逆接仮定の接続助詞「とも」は終止形に付く。"],
 ["ゆるさ","ゆるす","動詞","サ","未然形","四段","打消意志「じ」は未然形接続。"]]},
{n:63, a:"左京大夫道雅", p:"今はただ　【思ひ絶え】なむ　とばかりを　人づてならで　【言ふ】よしもがな", w:[
 ["思ひ絶え","思ひ絶ゆ","動詞","ヤ","連用形","下二段","複合動詞で一語。「なむ」＝完了「ぬ」未然形＋意志「む」で、連用形接続。"],
 ["言ふ","言ふ","動詞","ハ","連体形","四段","名詞「よし」に連なる。"]]},
{n:64, a:"権中納言定頼", p:"朝ぼらけ　宇治の川霧　【たえだえに】　【あらはれわたる】　瀬々の網代木", w:[
 ["たえだえに","たえだえなり","形容動詞","","連用形","ナリ活用","用言「あらはれわたる」に連なる。"],
 ["あらはれわたる","あらはれわたる","動詞","ラ","連体形","四段","複合動詞で一語（活用は後ろの「わたる」に従う）。名詞「網代木」に連なる。"]]},
{n:65, a:"相模", p:"【恨みわび】　【ほさ】ぬ袖だに　【ある】ものを　恋に【朽ち】なむ　名こそ【惜しけれ】", w:[
 ["恨みわび","恨みわぶ","動詞","バ","連用形","上二段","複合動詞で一語（活用は後ろの「わぶ」に従う）。連用中止法。"],
 ["ほさ","ほす","動詞","サ","未然形","四段","打消「ず」（連体形「ぬ」）は未然形接続。"],
 ["ある","あり","動詞","ラ","連体形","ラ行変格","接続助詞「ものを」は連体形に付く。"],
 ["朽ち","朽つ","動詞","タ","連用形","上二段","「なむ」＝完了「ぬ」未然形＋推量「む」で、連用形接続。"],
 ["惜しけれ","惜し","形容詞","","已然形","シク活用","係助詞「こそ」の結びで已然形。"]]},
{n:66, a:"前大僧正行尊", p:"もろともに　あはれと【思へ】　山桜　花よりほかに　【知る】人も【なし】", w:[
 ["思へ","思ふ","動詞","ハ","命令形","四段","山桜への呼びかけ。二句切れ。"],
 ["知る","知る","動詞","ラ","連体形","四段","名詞「人」に連なる。"],
 ["なし","なし","形容詞","","終止形","ク活用","文末で言い切り。"]]},
{n:67, a:"周防内侍", p:"春の夜の　夢ばかりなる　手枕に　【かひなく】【立た】む　名こそ【惜しけれ】", w:[
 ["かひなく","かひなし","形容詞","","連用形","ク活用","用言「立た」に連なる。「かひな（腕）」が掛けられている。"],
 ["立た","立つ","動詞","タ","未然形","四段","推量（婉曲）「む」は未然形接続。"],
 ["惜しけれ","惜し","形容詞","","已然形","シク活用","係助詞「こそ」の結びで已然形。"]]},
{n:68, a:"三条院", p:"心にも　【あら】でうき世に　【ながらへ】ば　【恋しかる】べき　夜半の月かな", w:[
 ["あら","あり","動詞","ラ","未然形","ラ行変格","打消の接続助詞「で」は未然形接続。"],
 ["ながらへ","ながらふ","動詞","ハ","未然形","下二段","未然形＋「ば」で仮定条件（もし〜ならば）。"],
 ["恋しかる","恋し","形容詞","","連体形","シク活用","推量「べし」は終止形接続だが、形容詞にはカリ活用の連体形「恋しかる」が付く。"]]},
{n:69, a:"能因法師", p:"嵐【吹く】　三室の山の　もみぢ葉は　竜田の川の　錦なりけり", w:[
 ["吹く","吹く","動詞","カ","連体形","四段","名詞「三室の山」に連なる。"]]},
{n:70, a:"良暹法師", p:"さびしさに　宿を【立ち出で】て　【ながむれ】ば　いづこも【同じ】　秋の夕暮れ", w:[
 ["立ち出で","立ち出づ","動詞","ダ","連用形","下二段","複合動詞で一語。接続助詞「て」は連用形接続。"],
 ["ながむれ","ながむ","動詞","マ","已然形","下二段","已然形＋「ば」で確定条件。"],
 ["同じ","同じ","形容詞","","終止形","シク活用","四句切れで言い切り。"]]},
{n:71, a:"大納言経信", p:"夕【され】ば　門田の稲葉　【おとづれ】て　葦のまろやに　秋風ぞ【吹く】", w:[
 ["され","さる","動詞","ラ","已然形","四段","「夕さる（夕方になる）」。已然形＋「ば」で確定条件。"],
 ["おとづれ","おとづる","動詞","ラ","連用形","下二段","接続助詞「て」は連用形接続。"],
 ["吹く","吹く","動詞","カ","連体形","四段","係助詞「ぞ」の結びで連体形。"]]},
{n:72, a:"祐子内親王家紀伊", p:"音に【聞く】　高師の浜の　あだ波は　【かけ】じや袖の　【濡れ】もこそ【すれ】", w:[
 ["聞く","聞く","動詞","カ","連体形","四段","名詞「高師の浜」に連なる。"],
 ["かけ","かく","動詞","カ","未然形","下二段","打消意志「じ」は未然形接続。"],
 ["濡れ","濡る","動詞","ラ","連用形","下二段","係助詞「も」「こそ」をはさんで「すれ」に連なる連用形。"],
 ["すれ","す","動詞","サ","已然形","サ行変格","係助詞「こそ」の結びで已然形。"]]},
{n:73, a:"権中納言匡房", p:"高砂の　尾の上の桜　【咲き】にけり　外山の霞　【立た】ずも【あら】なむ", w:[
 ["咲き","咲く","動詞","カ","連用形","四段","完了「ぬ」（連用形「に」）は連用形接続。"],
 ["立た","立つ","動詞","タ","未然形","四段","打消「ず」は未然形接続。"],
 ["あら","あり","動詞","ラ","未然形","ラ行変格","願望の終助詞「なむ」は未然形接続。"]]},
{n:74, a:"源俊頼朝臣", p:"【憂かり】ける　人を初瀬の　山おろしよ　【はげしかれ】とは　【祈ら】ぬものを", w:[
 ["憂かり","憂し","形容詞","","連用形","ク活用","過去「けり」は連用形接続（カリ活用）。"],
 ["はげしかれ","はげし","形容詞","","命令形","シク活用","「はげしくあれ」と命じる形。"],
 ["祈ら","祈る","動詞","ラ","未然形","四段","打消「ず」（連体形「ぬ」）は未然形接続。"]]},
{n:75, a:"藤原基俊", p:"【契りおき】し　させもが露を　命にて　あはれ今年の　秋も【いぬ】めり", w:[
 ["契りおき","契りおく","動詞","カ","連用形","四段","複合動詞で一語。過去「き」（連体形「し」）は連用形接続。"],
 ["いぬ","往ぬ","動詞","ナ","終止形","ナ行変格","推定「めり」は終止形接続。"]]},
{n:76, a:"法性寺入道前関白太政大臣", p:"わたの原　【漕ぎ出で】て【見れ】ば　ひさかたの　雲居に【まがふ】　沖つ白波", w:[
 ["漕ぎ出で","漕ぎ出づ","動詞","ダ","連用形","下二段","複合動詞で一語。接続助詞「て」は連用形接続。"],
 ["見れ","見る","動詞","マ","已然形","上一段","已然形＋「ば」で確定条件。"],
 ["まがふ","まがふ","動詞","ハ","連体形","四段","名詞「沖つ白波」に連なる。"]]},
{n:77, a:"崇徳院", p:"瀬をはやみ　岩に【せか】るる　滝川の　【われ】ても末に　【逢は】むとぞ【思ふ】", w:[
 ["せか","せく","動詞","カ","未然形","四段","受身「る」（連体形「るる」）は四段の未然形に付く。"],
 ["われ","わる","動詞","ラ","連用形","下二段","接続助詞「て」は連用形接続。"],
 ["逢は","逢ふ","動詞","ハ","未然形","四段","意志「む」は未然形接続。"],
 ["思ふ","思ふ","動詞","ハ","連体形","四段","係助詞「ぞ」の結びで連体形。"]]},
{n:78, a:"源兼昌", p:"淡路島　【かよふ】千鳥の　【鳴く】声に　幾夜【寝覚め】ぬ　須磨の関守", w:[
 ["かよふ","かよふ","動詞","ハ","連体形","四段","名詞「千鳥」に連なる。"],
 ["鳴く","鳴く","動詞","カ","連体形","四段","名詞「声」に連なる。"],
 ["寝覚め","寝覚む","動詞","マ","連用形","下二段","複合動詞で一語。「ぬ」は完了（連用形接続）と解するのが通説。"]]},
{n:79, a:"左京大夫顕輔", p:"秋風に　【たなびく】雲の　絶え間より　【もれ出づる】月の　影のさやけさ", w:[
 ["たなびく","たなびく","動詞","カ","連体形","四段","名詞「雲」に連なる。"],
 ["もれ出づる","もれ出づ","動詞","ダ","連体形","下二段","複合動詞で一語。名詞「月」に連なる。"]]},
{n:80, a:"待賢門院堀河", p:"【長から】む　心も【知ら】ず　黒髪の　【乱れ】て今朝は　ものをこそ【思へ】", w:[
 ["長から","長し","形容詞","","未然形","ク活用","推量（婉曲）「む」は未然形接続（カリ活用）。"],
 ["知ら","知る","動詞","ラ","未然形","四段","打消「ず」は未然形接続。"],
 ["乱れ","乱る","動詞","ラ","連用形","下二段","接続助詞「て」は連用形接続。"],
 ["思へ","思ふ","動詞","ハ","已然形","四段","係助詞「こそ」の結びで已然形。"]]},
{n:81, a:"後徳大寺左大臣", p:"ほととぎす　【鳴き】つる方を　【ながむれ】ば　ただ有明の　月ぞ【残れ】る", w:[
 ["鳴き","鳴く","動詞","カ","連用形","四段","完了「つ」（連体形「つる」）は連用形接続。"],
 ["ながむれ","ながむ","動詞","マ","已然形","下二段","已然形＋「ば」で確定条件。"],
 ["残れ","残る","動詞","ラ","已然形","四段","存続「り」は四段の已然形に付く（「サ未四已」）。命令形とする説もある。"]]},
{n:82, a:"道因法師", p:"【思ひわび】　さても命は　【ある】ものを　【憂き】に【堪へ】ぬは　涙なりけり", w:[
 ["思ひわび","思ひわぶ","動詞","バ","連用形","上二段","複合動詞で一語。連用中止法。"],
 ["ある","あり","動詞","ラ","連体形","ラ行変格","接続助詞「ものを」は連体形に付く。"],
 ["憂き","憂し","形容詞","","連体形","ク活用","下に「こと」を補って読む準体法。"],
 ["堪へ","堪ふ","動詞","ハ","未然形","下二段","打消「ず」（連体形「ぬ」）は未然形接続。"]]},
{n:83, a:"皇太后宮大夫俊成", p:"世の中よ　道こそ【なけれ】　【思ひ入る】　山の奥にも　鹿ぞ【鳴く】なる", w:[
 ["なけれ","なし","形容詞","","已然形","ク活用","係助詞「こそ」の結びで已然形。"],
 ["思ひ入る","思ひ入る","動詞","ラ","連体形","四段","複合動詞で一語。名詞「山」に連なる。"],
 ["鳴く","鳴く","動詞","カ","終止形","四段","推定「なり」は終止形接続（「ぞ」の結びは「なる」）。"]]},
{n:84, a:"藤原清輔朝臣", p:"【ながらへ】ば　またこのごろや　【しのば】れむ　【憂し】と【見】し世ぞ　今は【恋しき】", w:[
 ["ながらへ","ながらふ","動詞","ハ","未然形","下二段","未然形＋「ば」で仮定条件。"],
 ["しのば","しのぶ","動詞","バ","未然形","四段","自発「る」（連用形「れ」）は四段の未然形に付く。"],
 ["憂し","憂し","形容詞","","終止形","ク活用","格助詞「と」で引用される言い切りの形。"],
 ["見","見る","動詞","マ","連用形","上一段","過去「き」（連体形「し」）は連用形接続。"],
 ["恋しき","恋し","形容詞","","連体形","シク活用","係助詞「ぞ」の結びで連体形。"]]},
{n:85, a:"俊恵法師", p:"夜もすがら　もの【思ふ】ころは　【明けやら】で　閨のひまさへ　【つれなかり】けり", w:[
 ["思ふ","思ふ","動詞","ハ","連体形","四段","名詞「ころ」に連なる。"],
 ["明けやら","明けやる","動詞","ラ","未然形","四段","複合動詞で一語。打消の接続助詞「で」は未然形接続。"],
 ["つれなかり","つれなし","形容詞","","連用形","ク活用","過去「けり」は連用形接続（カリ活用）。"]]},
{n:86, a:"西行法師", p:"【嘆け】とて　月やはものを　【思は】する　【かこち顔なる】　わが涙かな", w:[
 ["嘆け","嘆く","動詞","カ","命令形","四段","「嘆け」と言って、の意。"],
 ["思は","思ふ","動詞","ハ","未然形","四段","使役「す」（連体形「する」）は四段の未然形に付く。"],
 ["かこち顔なる","かこち顔なり","形容動詞","","連体形","ナリ活用","名詞「涙」に連なる。"]]},
{n:87, a:"寂蓮法師", p:"村雨の　露もまだ【ひ】ぬ　槙の葉に　霧【立ちのぼる】　秋の夕暮れ", w:[
 ["ひ","干る","動詞","ハ","未然形","上一段","「干る（ひる）」はハ行上一段。打消「ず」（連体形「ぬ」）は未然形接続。"],
 ["立ちのぼる","立ちのぼる","動詞","ラ","連体形","四段","複合動詞で一語。名詞「秋の夕暮れ」に連なる。"]]},
{n:88, a:"皇嘉門院別当", p:"難波江の　葦のかりねの　ひとよゆゑ　みを【つくし】てや　【恋ひわたる】べき", w:[
 ["つくし","尽くす","動詞","サ","連用形","四段","「澪標（みをつくし）」との掛詞。接続助詞「て」は連用形接続。"],
 ["恋ひわたる","恋ひわたる","動詞","ラ","終止形","四段","複合動詞で一語。推量「べし」は終止形接続。"]]},
{n:89, a:"式子内親王", p:"玉の緒よ　【絶え】なば【絶え】ね　【ながらへ】ば　【忍ぶる】ことの　【弱り】もぞ【する】", w:[
 ["絶え","絶ゆ","動詞","ヤ","連用形","下二段","完了「ぬ」（未然形「な」）は連用形接続。"],
 ["絶え","絶ゆ","動詞","ヤ","連用形","下二段","完了「ぬ」（命令形「ね」）は連用形接続。"],
 ["ながらへ","ながらふ","動詞","ハ","未然形","下二段","未然形＋「ば」で仮定条件。"],
 ["忍ぶる","忍ぶ","動詞","バ","連体形","上二段","名詞「こと」に連なる。"],
 ["弱り","弱る","動詞","ラ","連用形","四段","係助詞「も」「ぞ」をはさんで「する」に連なる連用形。"],
 ["する","す","動詞","サ","連体形","サ行変格","係助詞「ぞ」の結びで連体形。"]]},
{n:90, a:"殷富門院大輔", p:"【見せ】ばやな　雄島のあまの　袖だにも　【濡れ】にぞ【濡れ】し　色は【変はら】ず", w:[
 ["見せ","見す","動詞","サ","未然形","下二段","願望の終助詞「ばや」は未然形接続。"],
 ["濡れ","濡る","動詞","ラ","連用形","下二段","「濡れに濡れ」の形で格助詞「に」に連なる連用形。"],
 ["濡れ","濡る","動詞","ラ","連用形","下二段","過去「き」（連体形「し」）は連用形接続。"],
 ["変はら","変はる","動詞","ラ","未然形","四段","打消「ず」は未然形接続。"]]},
{n:91, a:"後京極摂政前太政大臣", p:"きりぎりす　【鳴く】や霜夜の　さむしろに　衣【かたしき】　ひとりかも【寝】む", w:[
 ["鳴く","鳴く","動詞","カ","連体形","四段","間投助詞「や」をはさんで名詞「霜夜」に連なる。"],
 ["かたしき","かたしく","動詞","カ","連用形","四段","連用中止法。"],
 ["寝","寝","動詞","ナ","未然形","下二段","推量「む」は未然形接続（「かも」の結びで連体形「む」）。"]]},
{n:92, a:"二条院讃岐", p:"わが袖は　潮干に【見え】ぬ　沖の石の　人こそ【知ら】ね　【乾く】間も【なし】", w:[
 ["見え","見ゆ","動詞","ヤ","未然形","下二段","打消「ず」（連体形「ぬ」）は未然形接続。"],
 ["知ら","知る","動詞","ラ","未然形","四段","打消「ず」（已然形「ね」）は未然形接続。"],
 ["乾く","乾く","動詞","カ","連体形","四段","名詞「間」に連なる。"],
 ["なし","なし","形容詞","","終止形","ク活用","文末で言い切り。"]]},
{n:93, a:"鎌倉右大臣", p:"世の中は　常にもがもな　渚【漕ぐ】　あまの小舟の　綱手【かなし】も", w:[
 ["漕ぐ","漕ぐ","動詞","ガ","連体形","四段","名詞「あまの小舟」に連なる。"],
 ["かなし","かなし","形容詞","","終止形","シク活用","詠嘆の終助詞「も」は終止形に付く。"]]},
{n:94, a:"参議雅経", p:"み吉野の　山の秋風　小夜【更け】て　ふるさと【寒く】　衣【うつ】なり", w:[
 ["更け","更く","動詞","カ","連用形","下二段","接続助詞「て」は連用形接続。"],
 ["寒く","寒し","形容詞","","連用形","ク活用","連用中止法。"],
 ["うつ","打つ","動詞","タ","終止形","四段","推定「なり」は終止形接続。"]]},
{n:95, a:"前大僧正慈円", p:"【おほけなく】　うき世の民に　【おほふ】かな　わが【立つ】杣に　墨染の袖", w:[
 ["おほけなく","おほけなし","形容詞","","連用形","ク活用","用言「おほふ」に連なる。"],
 ["おほふ","おほふ","動詞","ハ","連体形","四段","詠嘆の終助詞「かな」は連体形に付く。"],
 ["立つ","立つ","動詞","タ","連体形","四段","名詞「杣」に連なる。"]]},
{n:96, a:"入道前太政大臣", p:"花【さそふ】　嵐の庭の　雪ならで　【ふりゆく】ものは　わが身なりけり", w:[
 ["さそふ","さそふ","動詞","ハ","連体形","四段","名詞「嵐」に連なる。"],
 ["ふりゆく","ふりゆく","動詞","カ","連体形","四段","複合動詞で一語。「降りゆく」と「古りゆく」の掛詞。名詞「もの」に連なる。"]]},
{n:97, a:"権中納言定家", p:"【来】ぬ人を　【まつ】ほの浦の　夕なぎに　【焼く】や藻塩の　身も【こがれ】つつ", w:[
 ["来","来","動詞","カ","未然形","カ行変格","「こ」と読む。打消「ず」（連体形「ぬ」）は未然形接続。"],
 ["まつ","待つ","動詞","タ","連体形","四段","地名「松帆」との掛詞。名詞「人」を待つ、の意で連体形。"],
 ["焼く","焼く","動詞","カ","連体形","四段","間投助詞「や」をはさんで名詞「藻塩」に連なる。"],
 ["こがれ","こがる","動詞","ラ","連用形","下二段","接続助詞「つつ」は連用形接続。"]]},
{n:98, a:"従二位家隆", p:"風【そよぐ】　ならの小川の　夕暮れは　みそぎぞ夏の　しるしなりける", w:[
 ["そよぐ","そよぐ","動詞","ガ","連体形","四段","名詞「ならの小川」に連なる。"]]},
{n:99, a:"後鳥羽院", p:"人も【をし】　人も【恨めし】　【あぢきなく】　世を【思ふ】ゆゑに　もの【思ふ】身は", w:[
 ["をし","愛し","形容詞","","終止形","シク活用","「いとしい」の意。言い切りの形。"],
 ["恨めし","恨めし","形容詞","","終止形","シク活用","二句切れ。"],
 ["あぢきなく","あぢきなし","形容詞","","連用形","ク活用","用言「思ふ」に連なる。"],
 ["思ふ","思ふ","動詞","ハ","連体形","四段","名詞「ゆゑ」に連なる。"],
 ["思ふ","思ふ","動詞","ハ","連体形","四段","名詞「身」に連なる。"]]},
{n:100, a:"順徳院", p:"ももしきや　【古き】軒端の　しのぶにも　なほあまり【ある】　昔なりけり", w:[
 ["古き","古し","形容詞","","連体形","ク活用","名詞「軒端」に連なる。"],
 ["ある","あり","動詞","ラ","連体形","ラ行変格","名詞「昔」に連なる。"]]}
];
const HK_SECS = [
  {name:"51〜75番", from:51, to:75},
  {name:"76〜100番", from:76, to:100},
  {name:"51〜100番　全首", from:51, to:100}
];
function hkPoems(s){ return HK.filter(h => h.n >= s.from && h.n <= s.to); }
function hkPts(s){ return hkPoems(s).reduce((n,h) => n + h.w.length*2, 0); }

/* ==================== 文法の基礎・敬語 ==================== */
/* 文法の基礎・敬語：現古館プリントより　no＝大問番号　【】＝傍線部 */
const KISO = [
 {no:"1", src:"基礎", conv:true, c:"◎", body:"文節の中に必ず一つある語を（　　　）と言う。",
  q:"空所に入る語を選べ。", opts:["自立語","付属語","活用語","体言"], a:1,
  why:"文節は必ず自立語を一つ含み、そこに付属語が付く。"},
 {no:"2", src:"基礎", conv:true, c:"◎", body:"助詞・助動詞をまとめて（　　　）と言い、これは一文節中に無かったり、二語以上あったりする。",
  q:"空所に入る語を選べ。", opts:["自立語","付属語","用言","接続語"], a:2,
  why:"付属語は単独では文節を作れず、数も一定しない。"},
 {no:"3", src:"基礎", conv:true, c:"◎", body:"下に来る語や係り結びなどによって語の形が変化することを（　　　）と言う。",
  q:"空所に入る語を選べ。", opts:["音便","活用","呼応","係り結び"], a:2,
  why:"下接する語によって語形が変わることを活用という。"},
 {no:"4", src:"基礎", conv:true, c:"◎", body:"係り結びの法則をおこす語を係助詞と言い、「ぞ」「なむ」「や」「か」の結びの形は（　　　）である。",
  q:"空所に入る語を選べ。", opts:["終止形","連体形","已然形","命令形"], a:2,
  why:"「ぞ・なむ・や・か」の結びは連体形。"},
 {no:"5", src:"基礎", conv:true, c:"◎", body:"「こそ」の結びの形は（　　　）である。",
  q:"空所に入る語を選べ。", opts:["終止形","連体形","已然形","命令形"], a:3,
  why:"「こそ」の結びは已然形。"},
 {no:"6", src:"基礎", conv:true, c:"◎", body:"疑問・反語の副詞があると、文末の形は（　　　）になる。",
  q:"空所に入る語を選べ。", opts:["終止形","連体形","已然形","命令形"], a:2,
  why:"「など」「いかで」などの疑問・反語の副詞があると、文末は連体形で結ぶ。"}
];

const KG = [
{g:"敬語の基礎", items:[
 {no:"69", src:"基礎", conv:true, c:"◎", body:"敬語には、丁寧語、尊敬語、謙譲語の三種類があるが、その並び順は（　　　）（　　　）（　　　）の順である。",
  q:"並び順として正しいものを選べ。",
  opts:["丁寧語　→　謙譲語　→　尊敬語","尊敬語　→　謙譲語　→　丁寧語","謙譲語　→　尊敬語　→　丁寧語","丁寧語　→　尊敬語　→　謙譲語"], a:3,
  why:"一語に重なるときの並び順。「奏し給ひ侍り」のように謙譲語→尊敬語→丁寧語の順にしか現れず、尊敬語→謙譲語という並びはありえない。三種がつねに揃うわけではないが、出てくる順序は変わらない。"},
 {no:"70-1", src:"基礎", conv:true, c:"◎", body:"誰からの敬意かの判断基準は、地の文か（　　　）かであり、前者なら筆者からの、後者なら（　　　）からの敬意である。",
  q:"一つめの空所に入る語を選べ。", opts:["会話文","和歌","漢文","詞書"], a:1,
  why:"地の文か会話文かで、誰からの敬意かが決まる。"},
 {no:"70-2", src:"基礎", conv:true, c:"◎", body:"誰からの敬意かの判断基準は、地の文か（　　　）かであり、前者なら筆者からの、後者なら（　　　）からの敬意である。",
  q:"二つめの空所に入る語を選べ。", opts:["話し手（会話主）","聞き手","動作の主体","筆者"], a:1,
  why:"会話文中の敬語は、その会話の話し手からの敬意。"},
 {no:"71-1", src:"基礎", conv:true, c:"◎", body:"誰への敬意かの判断基準は、尊敬語は（　　　）への敬意、謙譲語は（　　　）への敬意、丁寧語は（　　　）への敬意である。",
  q:"尊敬語は誰への敬意か。", opts:["動作の主体","動作の客体","聞き手・読み手","話し手"], a:1,
  why:"尊敬語はその動作をする人（主体）を高める。"},
 {no:"71-2", src:"基礎", conv:true, c:"◎", body:"誰への敬意かの判断基準は、尊敬語は（　　　）への敬意、謙譲語は（　　　）への敬意、丁寧語は（　　　）への敬意である。",
  q:"謙譲語は誰への敬意か。", opts:["動作の主体","動作の客体","聞き手・読み手","話し手"], a:2,
  why:"謙譲語は動作の受け手（客体）を高める。"},
 {no:"71-3", src:"基礎", conv:true, c:"◎", body:"誰への敬意かの判断基準は、尊敬語は（　　　）への敬意、謙譲語は（　　　）への敬意、丁寧語は（　　　）への敬意である。",
  q:"丁寧語は誰への敬意か。", opts:["動作の主体","動作の客体","聞き手・読み手","話し手"], a:3,
  why:"丁寧語は話を聞く人・読む人を高める。"},
 {no:"72-1", src:"基礎", conv:true, c:"◎", body:"絶対敬語には二種類あり、（　　　）は天皇・上皇へ申し上げるという意味、（　　　）はそれ以外の皇族に申し上げるという意味である。",
  q:"一つめの空所に入る語を選べ。", opts:["奏す","啓す","申す","聞こゆ"], a:1,
  why:"「奏す」は天皇・上皇に申し上げる。"},
 {no:"72-2", src:"基礎", conv:true, c:"◎", body:"絶対敬語には二種類あり、（　　　）は天皇・上皇へ申し上げるという意味、（　　　）はそれ以外の皇族に申し上げるという意味である。",
  q:"二つめの空所に入る語を選べ。", opts:["奏す","啓す","申す","聞こゆ"], a:2,
  why:"「啓す」は中宮・皇太子など、天皇・上皇以外の皇族に申し上げる。"},
 {no:"73-1", src:"基礎", conv:true, c:"◎", body:"二重尊敬は（　　　）とも呼ばれ、皇族などの著しく身分の高い者、もしくは二人以上高貴な人物がいたときの（　　　）に用いられる。",
  q:"一つめの空所に入る語を選べ。", opts:["最高敬語","絶対敬語","自敬表現","二方面への敬語"], a:1,
  why:"二重尊敬は最高敬語とも呼ぶ。"},
 {no:"73-2", src:"基礎", conv:true, c:"○", body:"二重尊敬は（　　　）とも呼ばれ、皇族などの著しく身分の高い者、もしくは二人以上高貴な人物がいたときの（　　　）に用いられる。",
  q:"二つめの空所に入る語を選べ。", opts:["区別","省略","反復","強調"], a:1,
  why:"高貴な人物が複数いるとき、より高い側に二重尊敬を用いて区別する。"}
]},
{g:"誰から誰への敬意", items:[
 {no:"74-1", src:"基礎", conv:true, c:"◎", body:"大将【奏し】【給ひ】【侍り】と翁尼に【のたまふ】。",
  q:"「奏し」は誰から誰への敬意か。",
  opts:["話し手から天皇・上皇への敬意","話し手から大将への敬意","筆者から大将への敬意","話し手から翁尼への敬意"], a:1,
  why:"「奏す」は天皇・上皇に申し上げる絶対敬語。会話文の中なので話し手からの敬意。"},
 {no:"74-2", src:"基礎", conv:true, c:"◎", body:"大将【奏し】【給ひ】【侍り】と翁尼に【のたまふ】。",
  q:"「給ひ」は誰から誰への敬意か。",
  opts:["話し手から天皇・上皇への敬意","話し手から大将への敬意","筆者から大将への敬意","話し手から翁尼への敬意"], a:2,
  why:"尊敬語なので動作の主体である大将への敬意。会話文中なので話し手からの敬意。"},
 {no:"74-3", src:"基礎", conv:true, c:"◎", body:"大将【奏し】【給ひ】【侍り】と翁尼に【のたまふ】。",
  q:"「侍り」は誰から誰への敬意か。",
  opts:["話し手から天皇・上皇への敬意","話し手から大将への敬意","筆者から大将への敬意","話し手から翁尼（聞き手）への敬意"], a:4,
  why:"丁寧語なので聞き手への敬意。聞き手は話しかけられている翁尼。"},
 {no:"74-4", src:"基礎", conv:true, c:"◎", body:"大将【奏し】【給ひ】【侍り】と翁尼に【のたまふ】。",
  q:"「のたまふ」は誰から誰への敬意か。",
  opts:["筆者から話し手への敬意","話し手から翁尼への敬意","筆者から翁尼への敬意","話し手から大将への敬意"], a:1,
  why:"地の文なので筆者からの敬意。尊敬語なので「のたまふ」の主体、すなわち話し手への敬意。"}
]},
{g:"「給ふ」の識別", items:[
 {no:"75-1", src:"基礎", conv:true, c:"◎", body:"「給ふ」には、ハ行四段活用とハ行（　　　）活用の二種類があり、前者は（　　　）の本動詞・補助動詞、後者は（　　　）の補助動詞として用いる。後者については用法が決まっており、「会話文」「手紙」の中だけで用いられるか、「見」「聞き」「（　　　）」「思ひ」の下に付くかのどちらかである。",
  q:"一つめの空所に入る語を選べ。", opts:["下二段","上二段","下一段","変格"], a:1,
  why:"謙譲の「給ふ」はハ行下二段活用。"},
 {no:"75-2", src:"基礎", conv:true, c:"◎", body:"「給ふ」には、ハ行四段活用とハ行（　　　）活用の二種類があり、前者は（　　　）の本動詞・補助動詞、後者は（　　　）の補助動詞として用いる。後者については用法が決まっており、「会話文」「手紙」の中だけで用いられるか、「見」「聞き」「（　　　）」「思ひ」の下に付くかのどちらかである。",
  q:"二つめの空所に入る語を選べ。", opts:["尊敬","謙譲","丁寧","使役"], a:1,
  why:"四段の「給ふ」は尊敬。"},
 {no:"75-3", src:"基礎", conv:true, c:"◎", body:"「給ふ」には、ハ行四段活用とハ行（　　　）活用の二種類があり、前者は（　　　）の本動詞・補助動詞、後者は（　　　）の補助動詞として用いる。後者については用法が決まっており、「会話文」「手紙」の中だけで用いられるか、「見」「聞き」「（　　　）」「思ひ」の下に付くかのどちらかである。",
  q:"三つめの空所に入る語を選べ。", opts:["尊敬","謙譲","丁寧","使役"], a:2,
  why:"下二段の「給ふ」は謙譲の補助動詞。本動詞としては用いない。"},
 {no:"75-4", src:"基礎", conv:true, c:"◎", body:"「給ふ」には、ハ行四段活用とハ行（　　　）活用の二種類があり、前者は（　　　）の本動詞・補助動詞、後者は（　　　）の補助動詞として用いる。後者については用法が決まっており、「会話文」「手紙」の中だけで用いられるか、「見」「聞き」「（　　　）」「思ひ」の下に付くかのどちらかである。",
  q:"四つめの空所に入る語を選べ。", opts:["覚え","仰せ","のたまひ","参り"], a:1,
  why:"下二段の「給ふ」は「見る・聞く・覚ゆ・思ふ」という知覚・心情の動詞に付く。"}
]}
];

const KISO_Q = mergeParts(KISO);
const KGQ = KG.map(g => ({g:g.g, qs:mergeParts(g.items)}));
const KG_ALL = [];
KGQ.forEach(g => g.qs.forEach(q => KG_ALL.push({g:g.g, d:q})));

/* ==================== 共通 ==================== */
const KANSUJI = ["一","二","三","四","五","六","七","八"];
const STORE_KEY = "genkokan-app-best-v1";
const EXAM_N = 20, EXAM_PASS = 18;
const VMODES = {
  meaning:{label:"意味から選ぶ", prompt:"つぎの意味にあたる語は"},
  cloze:  {label:"例文の空所",   prompt:"空所に入る語は"}
};
let vmode = "meaning";
let area = "home";
let state = null;

const stage = document.getElementById("stage");
const crumb = document.getElementById("crumb");

function loadBest(){ try{ return JSON.parse(localStorage.getItem(STORE_KEY) || "{}"); }catch(e){ return {}; } }
function saveBest(o){ try{ localStorage.setItem(STORE_KEY, JSON.stringify(o)); }catch(e){} }
function recordBest(key, score){
  const b = loadBest();
  if (b[key] === undefined || score > b[key]){ b[key] = score; saveBest(b); }
}
function shuffle(a){
  const r = a.slice();
  for (let i = r.length - 1; i > 0; i--){ const j = Math.floor(Math.random()*(i+1)); [r[i],r[j]]=[r[j],r[i]]; }
  return r;
}
function esc(t){ return String(t).replace(/&/g,"&amp;").replace(/</g,"&lt;"); }
function mark(p, cls){
  return esc(p).replace(/【(.+?)】/, '<span class="'+cls+'">$1</span>');
}
function stripMark(p){ return p.replace(/[【】]/g, ""); }
function setOfWord(w){ return SETS[Math.floor((w.n - WORDS[0].n)/10)]; }

/* ==================== トップ ==================== */
function renderHome(){
  clearTimer(); state = null; area = "home"; crumb.textContent = "";
  stage.innerHTML = `
    <div class="fade gates">
      <button class="gate" data-go="video">
        <span class="t mincho">授業動画</span>
        <span class="d">現代文・古文・漢文・作文・小論文・中学国語・小学国語・学習方略</span>
        <span class="n">${vidList().length ? `全${vidList().length}本` : "準備中"}</span>
      </button>
      <button class="gate" data-go="kami">
        <span class="t mincho">百人一首 上の句→下の句</span>
        <span class="d">頭文字モード／早押しモード（決まり字で高得点）</span>
        <span class="n">全100首　20首ずつ・全首通し</span>
      </button>
      <button class="gate" data-go="kiso">
        <span class="t mincho">文法の基礎</span>
        <span class="d">自立語・付属語・活用・係り結び</span>
        <span class="n">全${KISO_Q.length}問</span>
      </button>
      <button class="gate" data-go="yogen">
        <span class="t mincho">用言</span>
        <span class="d">動詞・形容詞・形容動詞の活用</span>
        <span class="n">大学入試過去問　全${YG_ALL.length}問</span>
      </button>
      <button class="gate" data-go="jodo">
        <span class="t mincho">助動詞</span>
        <span class="d">る・らる から り まで、識別と意味</span>
        <span class="n">大学入試過去問　全${JD_ALL.length}問</span>
      </button>
      <button class="gate" data-go="keigo">
        <span class="t mincho">敬語</span>
        <span class="d">敬意の方向、絶対敬語、「給ふ」の識別</span>
        <span class="n">全${KG_ALL.length}問</span>
      </button>
    </div>`;
  stage.querySelectorAll("[data-go]").forEach(b => {
    b.addEventListener("click", () => ({goi:renderGoiHome, waka:renderWakaHome, kiso:startKisoSet, yogen:renderYogenHome, waka2:startWaka2, hyaku:renderHkHome, kami:renderKamiHome, video:renderVideoHome,
     jodo:renderJodoHome, keigo:renderKeigoHome})[b.dataset.go]());
  });
}

/* ==================== 授業動画（YouTube 埋め込み） ==================== */
/* 動画の一覧は別ファイル videos.js に書く */
function vidList(){ return (typeof VIDEOS === "undefined" ? [] : VIDEOS).filter(v => Array.isArray(v) && v.length >= 4); }
function vidSubjects(){
  const base = typeof VIDEO_SUBJECTS === "undefined" ? [] : VIDEO_SUBJECTS.slice();
  vidList().forEach(v => { if (!base.includes(v[0])) base.push(v[0]); });
  return base;
}
function vidCats(subj){
  const cats = [];
  vidList().forEach(v => { if (v[0] === subj && !cats.includes(v[1])) cats.push(v[1]); });
  return cats;
}
/* YouTube の各種URL（youtu.be／watch?v=／shorts／embed／live）から動画IDを取り出す */
function ytId(url){
  const u = String(url).trim();
  const m = u.match(/(?:youtu\.be\/|[?&]v=|\/shorts\/|\/embed\/|\/live\/)([A-Za-z0-9_-]{11})/);
  if (m) return m[1];
  return /^[A-Za-z0-9_-]{11}$/.test(u) ? u : "";
}
function vidShell(crumbText, body, back){
  clearTimer(); state = null; area = "video"; crumb.textContent = crumbText;
  stage.innerHTML = `<div class="fade" style="display:flex;flex-direction:column;gap:18px;">${body}
    <div class="actions">${back ? `<button class="btn" id="vback">${esc(back.label)}</button>` : ""}<button class="btn" id="tohome">トップへ戻る</button></div></div>`;
  if (back) document.getElementById("vback").addEventListener("click", back.fn);
  document.getElementById("tohome").addEventListener("click", renderHome);
}
function renderVideoHome(){
  const cards = vidSubjects().map((s,i) => {
    const n = vidList().filter(v => v[0] === s).length;
    return `<button class="setcard" data-vs="${i}" ${n ? "" : "disabled"}>
      <span class="no mincho">${esc(s)}</span>
      <span class="range">${n ? `${vidCats(s).length}分類　${n}本` : "準備中"}</span><span class="best"></span>
    </button>`;
  }).join("");
  vidShell("授業動画", `<div class="sectitle">科目を選ぶ</div><div class="setgrid">${cards}</div>
    <div class="actions" style="justify-content:flex-end;"><button class="btn" id="vadmin">＋ 動画を追加</button></div>`);
  document.getElementById("vadmin").addEventListener("click", renderAdminStart);
  stage.querySelectorAll("[data-vs]").forEach(b => b.addEventListener("click", () => renderVideoSubject(vidSubjects()[Number(b.dataset.vs)])));
}
function renderVideoSubject(subj){
  const cats = vidCats(subj);
  const cards = cats.map((c,i) => `<button class="setcard" data-vc="${i}">
      <span class="no mincho">${esc(c)}</span>
      <span class="range">${vidList().filter(v => v[0] === subj && v[1] === c).length}本</span><span class="best"></span>
    </button>`).join("");
  vidShell(`授業動画 ＞ ${subj}`, `<div class="sectitle">${esc(subj)}　分類を選ぶ</div><div class="setgrid">${cards}</div>`,
    {label:"科目一覧へ", fn:renderVideoHome});
  stage.querySelectorAll("[data-vc]").forEach(b => b.addEventListener("click", () => renderVideoCat(subj, cats[Number(b.dataset.vc)])));
}
function renderVideoCat(subj, cat){
  const list = vidList().filter(v => v[0] === subj && v[1] === cat);
  const rows = list.map((v,i) => `<button class="choice vrow" data-vi="${i}">
      <span class="num">▶</span><span>${esc(v[2])}</span></button>`).join("");
  vidShell(`授業動画 ＞ ${subj}`, `<div class="sectitle">${esc(subj)}　${esc(cat)}</div><div class="choices">${rows}</div>`,
    {label:`${subj}の分類一覧へ`, fn:() => renderVideoSubject(subj)});
  stage.querySelectorAll("[data-vi]").forEach(b => b.addEventListener("click", () => renderVideoPlay(subj, cat, Number(b.dataset.vi))));
}
function renderVideoPlay(subj, cat, i){
  const list = vidList().filter(v => v[0] === subj && v[1] === cat), v = list[i], id = ytId(v[3]);
  const player = id
    ? `<div class="vwrap"><iframe src="https://www.youtube-nocookie.com/embed/${id}?rel=0&playsinline=1&autoplay=1"
         title="${esc(v[2])}" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
         referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div>
       <div class="hint" style="margin-top:10px;">再生されない場合は <a href="https://www.youtube.com/watch?v=${id}" target="_blank" rel="noopener">YouTubeで開く</a></div>`
    : `<div class="hint">この動画のURLを読み取れませんでした。videos.js のURLを確認してください。</div>`;
  vidShell(`授業動画 ＞ ${subj}`, `
    <div class="prompt">
      <div class="src">${esc(subj)}　${esc(cat)}</div>
      <p class="body" style="margin-bottom:12px;">${esc(v[2])}</p>
      ${player}
    </div>
    <div class="actions">
      ${i > 0 ? `<button class="btn" id="vprev">◀ 前の動画</button>` : ""}
      ${i < list.length - 1 ? `<button class="btn" id="vnext">次の動画 ▶</button>` : ""}
    </div>`, {label:`${cat}の一覧へ`, fn:() => renderVideoCat(subj, cat)});
  if (i > 0) document.getElementById("vprev").addEventListener("click", () => renderVideoPlay(subj, cat, i - 1));
  if (i < list.length - 1) document.getElementById("vnext").addEventListener("click", () => renderVideoPlay(subj, cat, i + 1));
}

/* ==================== 授業動画の追加（館長用） ==================== */
/* 仕組み：GitHub の合鍵（トークン）を館長のパスワードで暗号化して admin-key.js に置く。
   パスワードを入れると合鍵が戻り、その合鍵で videos.js に1行足して GitHub に保存する。 */
const GH = {owner:"genkokan", repo:"genkokan-goi", branch:"main"};
let ghToken = null;   // 認証が済んだら、このページを開いている間だけ覚えておく

const b64e = buf => btoa(String.fromCharCode(...new Uint8Array(buf)));
const b64d = s => Uint8Array.from(atob(s), c => c.charCodeAt(0));
async function deriveKey(pass, salt){
  const base = await crypto.subtle.importKey("raw", new TextEncoder().encode(pass), "PBKDF2", false, ["deriveKey"]);
  return crypto.subtle.deriveKey({name:"PBKDF2", salt, iterations:150000, hash:"SHA-256"},
    base, {name:"AES-GCM", length:256}, false, ["encrypt","decrypt"]);
}
async function sealToken(token, pass){
  const salt = crypto.getRandomValues(new Uint8Array(16)), iv = crypto.getRandomValues(new Uint8Array(12));
  const data = await crypto.subtle.encrypt({name:"AES-GCM", iv}, await deriveKey(pass, salt), new TextEncoder().encode(token));
  return {salt:b64e(salt), iv:b64e(iv), data:b64e(data)};
}
async function openToken(pass){
  const k = ADMIN_KEY;
  const plain = await crypto.subtle.decrypt({name:"AES-GCM", iv:b64d(k.iv)}, await deriveKey(pass, b64d(k.salt)), b64d(k.data));
  return new TextDecoder().decode(plain);
}
/* 日本語を含む文字列 ⇔ base64（GitHub の API はファイルの中身を base64 でやりとりする） */
const utf8b64 = s => { const b = new TextEncoder().encode(s); let t = ""; b.forEach(c => t += String.fromCharCode(c)); return btoa(t); };
const b64utf8 = s => new TextDecoder().decode(b64d(s.replace(/\s/g, "")));
async function ghGet(path, token){
  const r = await fetch(`https://api.github.com/repos/${GH.owner}/${GH.repo}/contents/${path}?ref=${GH.branch}&t=${Date.now()}`,
    {headers:{Authorization:`Bearer ${token}`, Accept:"application/vnd.github+json"}, cache:"no-store"});
  if (r.status === 404) return null;
  if (!r.ok) throw new Error(`読み込みに失敗（${r.status}）`);
  const j = await r.json();
  return {sha:j.sha, text:b64utf8(j.content)};
}
async function ghPut(path, text, sha, message, token){
  const r = await fetch(`https://api.github.com/repos/${GH.owner}/${GH.repo}/contents/${path}`, {
    method:"PUT", headers:{Authorization:`Bearer ${token}`, Accept:"application/vnd.github+json"},
    body:JSON.stringify({message, content:utf8b64(text), branch:GH.branch, ...(sha ? {sha} : {})})});
  if (!r.ok){
    const why = r.status === 401 ? "合鍵（トークン）が無効か、期限切れです"
              : r.status === 403 ? "合鍵に書き込みの許可がありません"
              : r.status === 409 ? "ほかの更新と重なりました。もう一度お試しください" : `エラー ${r.status}`;
    throw new Error(why);
  }
  return r.json();
}
/* videos.js の VIDEOS の閉じかっこ「];」の直前に1行足す */
function addVideoLine(text, row){
  const line = "  " + JSON.stringify(row).replace(/","/g, '", "') + ",\n";
  const start = text.indexOf("const VIDEOS");
  if (start < 0) throw new Error("videos.js の形が想定と違います");
  const end = text.indexOf("];", start);
  if (end < 0) throw new Error("videos.js の形が想定と違います");
  const head = text.slice(0, end);
  return head + (head.endsWith("\n") ? "" : "\n") + line + text.slice(end);
}

function adminShell(body){
  clearTimer(); state = null; area = "video"; crumb.textContent = "授業動画 ＞ 動画を追加";
  stage.innerHTML = `<div class="fade" style="display:flex;flex-direction:column;gap:18px;">${body}
    <div class="actions"><button class="btn" id="vback">授業動画へ戻る</button></div></div>`;
  document.getElementById("vback").addEventListener("click", renderVideoHome);
}
const adminMsg = (t, ng) => { const m = document.getElementById("amsg"); if (m){ m.textContent = t; m.style.color = ng ? "var(--shu)" : ""; } };

function renderAdminStart(){
  if (ghToken) return renderAdminForm();
  if (typeof ADMIN_KEY === "undefined") return renderAdminSetup();
  adminShell(`
    <div class="prompt">
      <div class="label">館長用：パスワードを入力</div>
      <input class="iin" id="apass" type="password" autocomplete="current-password" style="max-width:20em;margin-top:10px;">
      <div class="actions" style="margin-top:12px;"><button class="btn primary" id="ago">認証する</button></div>
      <div class="hint" id="amsg"></div>
    </div>`);
  const go = async () => {
    const p = document.getElementById("apass").value;
    if (!p) return;
    adminMsg("確認しています…");
    try { ghToken = await openToken(p); renderAdminForm(); }
    catch(e){ adminMsg("パスワードが違います", true); }
  };
  document.getElementById("ago").addEventListener("click", go);
  document.getElementById("apass").addEventListener("keydown", e => { if (e.key === "Enter"){ e.preventDefault(); go(); } });
  document.getElementById("apass").focus();
}

/* 初回だけ：合鍵とパスワードを登録し、admin-key.js を GitHub に保存する */
function renderAdminSetup(){
  adminShell(`
    <div class="prompt">
      <div class="label">初期設定（最初の1回だけ）</div>
      <div class="hint">GitHub で発行した合鍵（github_pat_… で始まる文字列）と、今後使うパスワードを決めてください。</div>
      <div class="sectitle" style="margin-top:12px;">合鍵（トークン）</div>
      <input class="iin" id="stok" data-w="1" type="password" autocomplete="off">
      <div class="sectitle" style="margin-top:12px;">パスワード</div>
      <input class="iin" id="sp1" type="password" autocomplete="new-password" style="max-width:20em;">
      <div class="sectitle" style="margin-top:12px;">パスワード（確認）</div>
      <input class="iin" id="sp2" type="password" autocomplete="new-password" style="max-width:20em;">
      <div class="actions" style="margin-top:12px;"><button class="btn primary" id="sgo">登録する</button></div>
      <div class="hint" id="amsg"></div>
    </div>`);
  document.getElementById("sgo").addEventListener("click", async () => {
    const tok = document.getElementById("stok").value.trim(), p1 = document.getElementById("sp1").value, p2 = document.getElementById("sp2").value;
    if (!tok || !p1) return adminMsg("合鍵とパスワードを入れてください", true);
    if (p1 !== p2) return adminMsg("確認用のパスワードが一致しません", true);
    adminMsg("登録しています…");
    try {
      const sealed = await sealToken(tok, p1);
      const old = await ghGet("admin-key.js", tok);
      const text = `/* 授業動画の追加に使う合鍵（館長のパスワードで暗号化済み）。手で書き換えないこと */\nconst ADMIN_KEY = ${JSON.stringify(sealed)};\n`;
      await ghPut("admin-key.js", text, old && old.sha, "授業動画：合鍵を登録", tok);
      window.ADMIN_KEY = sealed; ghToken = tok;
      adminMsg("登録しました。");
      renderAdminForm("初期設定が済みました。次からはパスワードだけで入れます。");
    } catch(e){ adminMsg("登録できませんでした：" + e.message, true); }
  });
}

/* 科目 → 分類 → 題名・URL → 更新 */
function renderAdminForm(notice){
  const subs = vidSubjects();
  adminShell(`
    ${notice ? `<div class="hint">${esc(notice)}</div>` : ""}
    <div class="prompt">
      <div class="label">① 科目を選ぶ</div>
      <div class="kakerow" style="flex-wrap:wrap;gap:8px;margin-top:8px;" id="asubs">
        ${subs.map((s,i) => `<button class="btn" data-as="${i}">${esc(s)}</button>`).join("")}
      </div>
      <div id="astep2"></div>
    </div>`);
  let subj = null, cat = null;
  const pick = (box, attr, b) => { box.querySelectorAll(`[${attr}]`).forEach(x => x.classList.toggle("primary", x === b)); };
  document.querySelectorAll("[data-as]").forEach(b => b.addEventListener("click", () => {
    subj = subs[Number(b.dataset.as)]; cat = null;
    pick(document.getElementById("asubs"), "data-as", b);
    const cats = vidCats(subj);
    document.getElementById("astep2").innerHTML = `
      <div class="label" style="margin-top:18px;">② 分類を選ぶ</div>
      <div class="kakerow" style="flex-wrap:wrap;gap:8px;margin-top:8px;" id="acats">
        ${cats.map((c,i) => `<button class="btn" data-ac="${i}">${esc(c)}</button>`).join("")}
        <button class="btn" data-ac="new">＋ 新しい分類</button>
      </div>
      <input class="iin" id="anewcat" data-w="1" type="text" placeholder="新しい分類の名前（例：共通テスト対策）" style="display:none;margin-top:8px;">
      <div class="label" style="margin-top:18px;">③ 動画の題名</div>
      <input class="iin" id="atitle" data-w="1" type="text" placeholder="例：2026年度 大問1" style="margin-top:8px;">
      <div class="label" style="margin-top:18px;">④ YouTube のリンク</div>
      <input class="iin" id="aurl" data-w="1" type="url" placeholder="https://youtu.be/…" style="margin-top:8px;">
      <div class="hint" id="aid"></div>
      <div class="actions" style="margin-top:14px;"><button class="btn primary" id="aput">更新する</button></div>
      <div class="hint" id="amsg"></div>`;
    const nc = document.getElementById("anewcat");
    document.querySelectorAll("[data-ac]").forEach(c => c.addEventListener("click", () => {
      pick(document.getElementById("acats"), "data-ac", c);
      if (c.dataset.ac === "new"){ cat = null; nc.style.display = ""; nc.focus(); }
      else { cat = cats[Number(c.dataset.ac)]; nc.style.display = "none"; }
    }));
    const url = document.getElementById("aurl");
    url.addEventListener("input", () => {
      const id = ytId(url.value);
      document.getElementById("aid").textContent = url.value.trim() ? (id ? `動画ID：${id}（読み取りOK）` : "YouTube のリンクとして読み取れません") : "";
    });
    document.getElementById("aput").addEventListener("click", async () => {
      const c = cat || nc.value.trim(), t = document.getElementById("atitle").value.trim(), u = url.value.trim();
      if (!c) return adminMsg("分類を選ぶか、新しい分類の名前を入れてください", true);
      if (!t) return adminMsg("題名を入れてください", true);
      if (!ytId(u)) return adminMsg("YouTube のリンクを確認してください", true);
      const btn = document.getElementById("aput"); btn.disabled = true;
      adminMsg("保存しています…");
      try {
        const cur = await ghGet("videos.js", ghToken);
        if (!cur) throw new Error("videos.js が見つかりません");
        const row = [subj, c, t, u];
        await ghPut("videos.js", addVideoLine(cur.text, row), cur.sha, `授業動画を追加：${subj}／${c}／${t}`, ghToken);
        if (typeof VIDEOS !== "undefined") VIDEOS.push(row);
        renderAdminDone(row);
      } catch(e){ btn.disabled = false; adminMsg("保存できませんでした：" + e.message, true); }
    });
  }));
}
function renderAdminDone(row){
  adminShell(`
    <div class="prompt">
      <div class="label">追加しました</div>
      <p class="body" style="margin-top:8px;">${esc(row[0])}　＞　${esc(row[1])}　＞　${esc(row[2])}</p>
      <div class="hint">生徒の画面に出るまで1〜2分かかります（GitHub の公開作業待ち）。</div>
      <div class="actions" style="margin-top:12px;">
        <button class="btn primary" id="amore">続けて追加する</button>
        <button class="btn" id="aview">この分類を見る</button>
      </div>
    </div>`);
  document.getElementById("amore").addEventListener("click", () => renderAdminForm());
  document.getElementById("aview").addEventListener("click", () => renderVideoCat(row[0], row[1]));
}

function backBar(label, fn){
  const el = document.createElement("div");
  el.className = "actions";
  el.innerHTML = `<button class="btn" id="back">${label}</button>`;
  el.querySelector("#back").addEventListener("click", fn);
  return el;
}

/* ==================== 語彙 一覧 ==================== */
function renderGoiHome(){
  clearTimer(); state = null; area = "goi"; crumb.textContent = "語彙";
  const best = loadBest();
  const cards = SETS.map((set,i) => {
    const b = best[`goi-${vmode}-${i}`];
    return `<button class="setcard" data-set="${i}">
      <span class="no mincho">第${KANSUJI[i]}集</span>
      <span class="range">${set[0].n}–${set[set.length-1].n}　全${set.length}問</span>
      <span class="best">${b === undefined ? "" : `最高 ${b} / ${set.length}`}</span>
    </button>`;
  }).join("");
  const eb = best[`goi-${vmode}-exam`];
  stage.innerHTML = `
    <div class="fade" style="display:flex;flex-direction:column;gap:18px;">
      <div class="modes" role="tablist">
        <button role="tab" data-vm="meaning" aria-selected="${vmode==="meaning"}">${VMODES.meaning.label}</button>
        <button role="tab" data-vm="cloze" aria-selected="${vmode==="cloze"}">${VMODES.cloze.label}</button>
      </div>
      <div class="setgrid">${cards}</div>
      <button class="examcard" id="exam">
        <span style="display:flex;flex-direction:column;gap:1px;">
          <span class="t mincho">通しテスト</span>
          <span class="d">全76語から20問を無作為抽出　18問以上で合格</span>
        </span>
        <span class="r">${eb === undefined ? "挑戦" : `最高 ${eb} / ${EXAM_N}`}</span>
      </button>
      <div class="actions"><button class="btn" id="tohome">トップへ戻る</button></div>
    </div>`;
  stage.querySelectorAll("[data-vm]").forEach(b => b.addEventListener("click", () => { vmode = b.dataset.vm; renderGoiHome(); }));
  stage.querySelectorAll(".setcard").forEach(b => b.addEventListener("click", () => startGoiSet(Number(b.dataset.set))));
  document.getElementById("exam").addEventListener("click", startGoiExam);
  document.getElementById("tohome").addEventListener("click", renderHome);
}

/* ==================== 和歌 一覧 ==================== */
function renderWakaHome(){
  clearTimer(); state = null; area = "waka"; crumb.textContent = "和歌の修辞法";
  const best = loadBest();
  const cards = WAKA_SECTIONS.map(s => {
    const b = best[`waka-${s.id}`];
    const pt = wakaPts(s);
    return `<button class="setcard" data-sec="${s.id}">
      <span class="no mincho">${s.name}</span>
      <span class="range">全${s.data.length}問${pt !== s.data.length ? `　${pt}組` : ""}</span>
      <span class="best">${b === undefined ? "" : `最高 ${b} / ${pt}`}</span>
    </button>`;
  }).join("");
  const total = WAKA_SECTIONS.reduce((a,s) => a + s.data.length, 0);
  const tpt = WAKA_SECTIONS.reduce((a,s) => a + wakaPts(s), 0);
  const eb = best["waka-exam"];
  stage.innerHTML = `
    <div class="fade" style="display:flex;flex-direction:column;gap:18px;">
      <div class="setgrid">${cards}</div>
      <button class="examcard" id="exam">
        <span style="display:flex;flex-direction:column;gap:1px;">
          <span class="t mincho">通しテスト</span>
          <span class="d">全${total}問（${tpt}点）から20問を無作為抽出　9割以上で合格</span>
        </span>
        <span class="r">${eb === undefined ? "挑戦" : `最高 ${eb}`}</span>
      </button>
      <div class="actions"><button class="btn" id="tohome">トップへ戻る</button></div>
    </div>`;
  stage.querySelectorAll(".setcard").forEach(b => b.addEventListener("click", () => startWakaSec(b.dataset.sec)));
  document.getElementById("exam").addEventListener("click", startWakaExam);
  document.getElementById("tohome").addEventListener("click", renderHome);
}

/* ==================== 助動詞 一覧 ==================== */
function renderJodoHome(){
  clearTimer(); state = null; area = "jodo"; crumb.textContent = "助動詞";
  const best = loadBest();
  const cards = JDR.map((c,i) => {
    const b = best[`jodo-${i}`];
    const d = jodoPlan(c);
    return `<button class="setcard" data-jd="${i}">
      <span class="no mincho">${esc(c.g)}</span>
      <span class="range">${esc(d.label)}</span>
      <span class="best">${b === undefined ? "" : `最高 ${b} / ${d.pts}`}</span>
    </button>`;
  }).join("");
  const eb = best["jodo-exam"];
  stage.innerHTML = `
    <div class="fade" style="display:flex;flex-direction:column;gap:18px;">
      <div class="setgrid tight">${cards}</div>
      <button class="examcard" id="exam">
        <span style="display:flex;flex-direction:column;gap:1px;">
          <span class="t mincho">通しテスト</span>
          <span class="d">入試問題 全${JD_ALL.length}問から20点分を無作為抽出　9割以上で合格</span>
        </span>
        <span class="r">${eb === undefined ? "挑戦" : `最高 ${eb}点`}</span>
      </button>
      <div class="actions"><button class="btn" id="tohome">トップへ戻る</button></div>
    </div>`;
  stage.querySelectorAll("[data-jd]").forEach(b => b.addEventListener("click", () => startJdSec(Number(b.dataset.jd))));
  document.getElementById("exam").addEventListener("click", startJdExam);
  document.getElementById("tohome").addEventListener("click", renderHome);
}
/* 分野の中身：活用表・意味・識別基準・問題 */
function jodoPlan(c){
  const q = [];
  c.units.forEach(u => {
    q.push({t:"conj", u});
    if (u.only !== "conj"){
      q.push({t:"imi", u});
      if (u.meanings.length > 1 && u.pool) q.push({t:"kijun", u});
    }
  });
  const grp = c.jd ? JDQ.find(g => g.g === c.jd) : null;
  const qs = grp ? grp.qs : [];
  const pts = q.reduce((n,x) => n + (x.t === "conj" ? (x.u.conj2 ? 12 : 6) : x.u.meanings.length), 0)
            + qs.reduce((n,x) => n + x.parts.length, 0);
  const bits = [];
  if (c.units.length) bits.push(`活用表${c.units.length}`);
  if (qs.length) bits.push(`問題${qs.length}`);
  return {drills:q, qs, pts, label:bits.join("・") + `　${pts}点`};
}

/* ==================== 用言 一覧 ==================== */
function renderYogenHome(){
  clearTimer(); state = null; area = "yogen"; crumb.textContent = "用言";
  const best = loadBest();
  const cards = YGQ.map((g,i) => {
    const b = best[`yogen-${i}`];
    const pts = g.qs.reduce((n,q) => n + q.parts.length, 0);
    return `<button class="setcard" data-yg="${i}">
      <span class="no mincho">${esc(g.g)}</span>
      <span class="range">全${g.qs.length}問</span>
      <span class="best">${b === undefined ? "" : `最高 ${b} / ${pts}`}</span>
    </button>`;
  }).join("");
  const tcards = YGT.map((t,i) => {
    const b = best[`yogen-t${i}`];
    return `<button class="setcard" data-ygt="${i}">
      <span class="no mincho">${esc(t.g)}</span>
      <span class="range">活用表${t.units.length}　${t.units.reduce((n,u)=>n+(u.conj2?12:6),0)}点</span>
      <span class="best">${b === undefined ? "" : `最高 ${b} / ${t.units.reduce((n,u)=>n+(u.conj2?12:6),0)}`}</span>
    </button>`;
  }).join("");
  const eb = best["yogen-exam"];
  stage.innerHTML = `
    <div class="fade" style="display:flex;flex-direction:column;gap:18px;">
      <div class="sectitle">活用表を書く</div>
      <div class="setgrid">${tcards}</div>
      <div class="sectitle">入試問題</div>
      <div class="setgrid tight">${cards}</div>
      <button class="examcard" id="exam">
        <span style="display:flex;flex-direction:column;gap:1px;">
          <span class="t mincho">通しテスト</span>
          <span class="d">全${YG_ALL.length}問から20点分を無作為抽出　9割以上で合格</span>
        </span>
        <span class="r">${eb === undefined ? "挑戦" : `最高 ${eb}点`}</span>
      </button>
      <div class="actions"><button class="btn" id="tohome">トップへ戻る</button></div>
    </div>`;
  stage.querySelectorAll("[data-ygt]").forEach(b => b.addEventListener("click", () => startYgtSec(Number(b.dataset.ygt))));
  stage.querySelectorAll("[data-yg]").forEach(b => b.addEventListener("click", () => startYgSec(Number(b.dataset.yg))));
  document.getElementById("exam").addEventListener("click", startYgExam);
  document.getElementById("tohome").addEventListener("click", renderHome);
}

/* ==================== 敬語 一覧 ==================== */
function renderKeigoHome(){
  clearTimer(); state = null; area = "keigo"; crumb.textContent = "敬語";
  const best = loadBest();
  const cards = KGQ.map((g,i) => {
    const b = best[`keigo-${i}`];
    const pts = g.qs.reduce((n,q) => n + q.parts.length, 0);
    return `<button class="setcard" data-kg="${i}">
      <span class="no mincho">${esc(g.g)}</span>
      <span class="range">全${g.qs.length}問</span>
      <span class="best">${b === undefined ? "" : `最高 ${b} / ${pts}`}</span>
    </button>`;
  }).join("");
  stage.innerHTML = `
    <div class="fade" style="display:flex;flex-direction:column;gap:18px;">
      <div class="setgrid">${cards}</div>
      <div class="actions"><button class="btn" id="tohome">トップへ戻る</button></div>
    </div>`;
  stage.querySelectorAll("[data-kg]").forEach(b => b.addEventListener("click", () => startKgSec(Number(b.dataset.kg))));
  document.getElementById("tohome").addEventListener("click", renderHome);
}

/* ==================== 出題キューの組み立て ==================== */
function jq(gname, it){ return {t:"jd", d:it, sec:gname}; }
function startJdSec(gi){
  const c = JDR[gi], plan = jodoPlan(c);
  const queue = plan.drills.concat(shuffle(plan.qs).map(q => jq(c.jd || c.g, q)));
  state = newState({area:"jodo", kind:"set", secId:gi, title:c.g, key:`jodo-${gi}`, queue});
  renderQuestion();
}
function startKisoSet(){
  clearTimer(); area = "kiso"; crumb.textContent = "文法の基礎";
  state = newState({area:"kiso", kind:"set", secId:0, title:"文法の基礎", key:"kiso",
                    queue: shuffle(KISO_Q).map(q => jq("文法の基礎", q))});
  renderQuestion();
}
function startKgSec(gi){
  const g = KGQ[gi];
  state = newState({area:"keigo", kind:"set", secId:gi, title:g.g, key:`keigo-${gi}`,
                    queue: shuffle(g.qs).map(q => jq(g.g, q))});
  renderQuestion();
}
/* --- 百人一首の用言：品詞・活用の行・活用形を打ち込む --- */
const MARU = ["①","②","③","④","⑤","⑥","⑦","⑧","⑨"];
/* 活用の種類：「カ四」「カ行四段」「カ行四段活用」「カ変」「ク」「ク活用」などを正解にする */
const KIND_SHORT = {"四段":"四","上一段":"上一","上二段":"上二","下一段":"下一","下二段":"下二"};
function hkKindAcc(w){
  const k = w[5], G = w[3], acc = [];
  if (w[2] !== "動詞"){                       // ク活用・シク活用・ナリ活用・タリ活用
    const b = k.replace("活用","");
    acc.push(b, b + "活用", (w[2] === "形容詞" ? "形" : "形動") + b);
  } else if (/変格/.test(k)){                 // カ行変格 など
    acc.push(G + "変", G + "変格", G + "行変格", G + "行変格活用", G + "変格活用");
  } else {
    const sh = KIND_SHORT[k];
    [G, G + "行"].forEach(pre => [sh, k, k + "活用"].forEach(b => acc.push(pre + b)));
  }
  return acc.map(normIn);
}
function hkKindOk(w, val){ return hkKindAcc(w).includes(normIn(val)); }
const KEI_ABBR = {"未然形":"未","連用形":"用","終止形":"止","連体形":"体","已然形":"已","命令形":"命"};
function hkKeiOk(w, val){
  const v = normIn(val), k = w[4];
  return [k, k.replace("形",""), KEI_ABBR[k]].includes(v);
}
function hkLine(w, k){
  const kind = w[2] === "動詞" ? (/変格/.test(w[5]) ? `${w[5]}活用` : `${w[3]}行${w[5]}活用`)
                               : `${w[5]}`;
  return `${MARU[k]}「${w[0]}」＝${w[1]}（${kind}の${w[2]}）の${w[4]}`;
}
function hkPoemHtml(h){
  let k = 0;
  return esc(h.p).replace(/【(.+?)】/g, (m, t) => `<span class="hl">${t}<sup class="hkno">${MARU[k++]}</sup></span>`);
}
function rHk(q){
  const h = q.h;
  const cells = [];   // {id, ok}
  const rows = h.w.map((w,k) => {
    const last = k === h.w.length - 1 ? " last" : "";
    const ids = ["g"+k, "k"+k];
    cells.push({id:ids[0], ok:v => hkKindOk(w,v)}, {id:ids[1], ok:v => hkKeiOk(w,v)});
    const inp = (id, lab) => `<div class="cv${last}"><input class="cin" id="${id}" type="text" aria-label="${MARU[k]}${esc(w[0])} ${lab}"
        autocomplete="off" autocapitalize="off" autocorrect="off" spellcheck="false"><span class="fb" id="f${id}"></span></div>`;
    return `<div class="ck mincho${last}">${MARU[k]}${esc(w[0])}</div>${inp(ids[0],"活用の種類")}${inp(ids[1],"活用形")}`;
  }).join("");
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="src">${h.n}番　${esc(h.a)}</div>
      <p class="body long">${hkPoemHtml(h)}</p>
      <div class="label" style="margin-top:14px;">傍線部の用言の活用の種類と活用形を打ち込む</div>
      <div class="hint">活用の種類は「カ四」「カ行四段」「カ変」「ク」「ナリ」など。活用形は「未」「未然」「未然形」のいずれでも可。</div>
      <div class="conjtable hktable">
        <div class="hd"></div><div class="hd">活用の種類</div><div class="hd">活用形</div>
        ${rows}
      </div>
    </div>`);
  const ins = cells.map(c => document.getElementById(c.id));
  const sub = document.getElementById("submit");
  sub.disabled = false;
  const tally = () => {
    const n = ins.filter(x => x.value.trim() === "").length;
    sub.textContent = n ? `解答する（未記入 ${n}）` : "解答する";
  };
  tally();
  ins.forEach((x,i) => {
    x.addEventListener("input", tally);
    x.addEventListener("keydown", e => {
      if (e.key === "Enter" && !e.isComposing){
        e.preventDefault();
        if (i < ins.length - 1) ins[i+1].focus();
        else { x.blur(); sub.click(); }
      }
    });
  });
  ins[0].focus();
  onSubmit(() => {
    let got = 0;
    cells.forEach((c,i) => {
      const blank = ins[i].value.trim() === "";
      const ok = c.ok(ins[i].value);
      if (ok) got++;
      ins[i].disabled = true;
      ins[i].classList.add(ok ? "in-ok" : "in-ng");
      if (blank) ins[i].value = ok ? "○" : "未記入";
      document.getElementById("f" + c.id).innerHTML = ok
        ? '<span class="mk ok">○</span>' : '<span class="mk ng">×</span>';
    });
    finish(got === cells.length,
      `<span class="gloss"><b>${h.n}番</b>　${esc(h.a)}</span>
       ${h.w.map((w,k) => `<span class="why">${esc(hkLine(w,k))}</span><span class="note">${esc(w[6])}</span>`).join("")}`,
      got, cells.length);
  });
}
function renderHkHome(){
  clearTimer(); state = null; area = "hyaku"; crumb.textContent = "51〜100用言";
  const best = loadBest();
  const cards = HK_SECS.map((s,i) => {
    const b = best[`yogen-h${i}`];
    return `<button class="setcard" data-hk="${i}">
      <span class="no mincho">${esc(s.name)}</span>
      <span class="range">${hkPoems(s).length}首　${hkPts(s)}点</span>
      <span class="best">${b === undefined ? "" : `最高 ${b} / ${hkPts(s)}`}</span>
    </button>`;
  }).join("");
  stage.innerHTML = `
    <div class="fade" style="display:flex;flex-direction:column;gap:18px;">
      <div class="sectitle">傍線部の用言の活用の種類と活用形を打ち込む（歌の順はランダム）</div>
      <div class="setgrid">${cards}</div>
      <div class="actions"><button class="btn" id="tohome">トップへ戻る</button></div>
    </div>`;
  stage.querySelectorAll("[data-hk]").forEach(b => b.addEventListener("click", () => startHkSec(Number(b.dataset.hk))));
  document.getElementById("tohome").addEventListener("click", renderHome);
}
function startWaka2(){
  crumb.textContent = "76〜100修辞法";
  state = newState({area:"waka2", kind:"set", title:"百人一首 76〜100番 修辞法", key:"waka2",
                    queue: shuffle(W2_ALL)});
  renderQuestion();
}
function startHkSec(i){
  const s = HK_SECS[i];
  crumb.textContent = "51〜100用言";
  state = newState({area:"hyaku", kind:"set", hk:i, title:`百人一首 ${s.name}`, key:`yogen-h${i}`,
                    queue: shuffle(hkPoems(s)).map(h => ({t:"hk", h}))});
  renderQuestion();
}
const KAMI_Y = KAMI.map(h => h.y.replace(/[\s　]/g, ""));
/* 決まり字：現代仮名遣いの読みで、ほかの99首と区別できる最短の文字数 */
const KAMI_KIM = KAMI_Y.map((y,i) => {
  let L = 1;
  KAMI_Y.forEach((z,j) => {
    if (i === j) return;
    let c = 0; while (c < y.length && y[c] === z[c]) c++;
    L = Math.max(L, c + 1);
  });
  return L;
});
KAMI.forEach((h,i) => { h.yy = KAMI_Y[i]; h.kim = KAMI_KIM[i]; });
const KAMI_SETS = [
  {name:"1〜20番", from:1, to:20}, {name:"21〜40番", from:21, to:40}, {name:"41〜60番", from:41, to:60},
  {name:"61〜80番", from:61, to:80}, {name:"81〜100番", from:81, to:100}, {name:"全100首", from:1, to:100}
];
const KMODES = {
  a:{label:"頭文字モード", d:"下の句の最初の1字を打ち、出てきた候補から選ぶ", pt:1},
  d:{label:"早押しモード", d:"上の句が1字ずつ現れる。分かった時点で止めて下の句を選ぶ", pt:3}
};
const KSPEED = {slow:{label:"ゆっくり", ms:650}, mid:{label:"ふつう", ms:420}, fast:{label:"はやい", ms:260}};
let kmode = "a", kspeed = "mid";
function kamiPoems(s){ return KAMI.filter(h => h.n >= s.from && h.n <= s.to); }
/* 頭文字の比較：カタカナ→ひらがなに直すだけ。「を」と「お」などは区別する（歴史的仮名遣いのまま） */
function kanaHead(t){ return normIn(t).charAt(0); }

function renderKamiHome(){
  clearTimer(); state = null; area = "kami"; crumb.textContent = "百人一首 上の句→下の句";
  const best = loadBest();
  const cards = KAMI_SETS.map((s,i) => {
    const b = best[`kami-${kmode}-${i}`], pts = kamiPoems(s).length * KMODES[kmode].pt;
    return `<button class="setcard" data-ks="${i}">
      <span class="no mincho">${esc(s.name)}</span>
      <span class="range">${kamiPoems(s).length}首　${pts}点</span>
      <span class="best">${b === undefined ? "" : `最高 ${b} / ${pts}`}</span>
    </button>`;
  }).join("");
  stage.innerHTML = `
    <div class="fade" style="display:flex;flex-direction:column;gap:18px;">
      <div class="modes" role="tablist">
        ${Object.keys(KMODES).map(m => `<button role="tab" data-km="${m}" aria-selected="${kmode===m}">${KMODES[m].label}</button>`).join("")}
      </div>
      <div class="sectitle">${esc(KMODES[kmode].d)}${kmode === "d" ? "　決まり字までに止めれば3点、上の句の途中なら2点、出きってからなら1点" : ""}</div>
      ${kmode === "d" ? `<div class="modes kspeed" role="tablist" style="grid-template-columns:repeat(3,1fr);">
        ${Object.keys(KSPEED).map(k => `<button role="tab" data-sp="${k}" aria-selected="${kspeed===k}">${KSPEED[k].label}</button>`).join("")}
      </div>` : ""}
      <div class="setgrid">${cards}</div>
      <div class="actions"><button class="btn" id="tohome">トップへ戻る</button></div>
    </div>`;
  stage.querySelectorAll("[data-km]").forEach(b => b.addEventListener("click", () => { kmode = b.dataset.km; renderKamiHome(); }));
  stage.querySelectorAll("[data-sp]").forEach(b => b.addEventListener("click", () => { kspeed = b.dataset.sp; renderKamiHome(); }));
  stage.querySelectorAll("[data-ks]").forEach(b => b.addEventListener("click", () => startKami(Number(b.dataset.ks))));
  document.getElementById("tohome").addEventListener("click", renderHome);
}
function startKami(i){
  const s = KAMI_SETS[i];
  crumb.textContent = "百人一首 上の句→下の句";
  state = newState({area:"kami", kind:"set", kset:i, kmode, title:`${KMODES[kmode].label}　${s.name}`, key:`kami-${kmode}-${i}`,
                    queue: shuffle(kamiPoems(s)).map(h => ({t:"k" + kmode, h}))});
  renderQuestion();
}
function kamiAnswerHtml(h, extra){
  return `<span class="gloss"><b>${h.n}番</b>　${esc(h.a)}</span>
    <span class="filled">${esc(h.k)}<br><em>${esc(h.s)}</em></span>` + (extra || "");
}

/* --- 頭文字モード --- */
function rKa(q){
  const h = q.h;
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="src">${h.n}番　${esc(h.a)}</div>
      <p class="body">${esc(h.k)}</p>
      <div class="label" style="margin-top:14px;">下の句の最初の1字を歴史的仮名遣いで打ち込む（「を」と「お」は区別します）</div>
      <div class="kakerow" style="max-width:20em;">
        <input class="iin" id="head" type="text" autocomplete="off" autocapitalize="off" autocorrect="off" spellcheck="false" aria-label="下の句の最初の1字">
        <button class="btn" id="cand" style="white-space:nowrap;flex:0 0 auto;">候補を出す</button>
      </div>
      <div class="actions" style="margin-top:10px;"><button class="btn" id="skip">わからない（スキップ）</button></div>
    </div>
    <div id="cands"></div>`);
  const inp = document.getElementById("head"), cb = document.getElementById("cand");
  inp.focus();
  const go = () => {
    const c = kanaHead(inp.value);
    if (!c || state.answered || inp.disabled) return;
    inp.disabled = true; cb.disabled = true;
    const sk = document.getElementById("skip"); if (sk) sk.closest(".actions").remove();
    const list = KAMI.filter(x => kanaHead(x.h) === c);
    if (!list.some(x => x.n === h.n)) inp.classList.add("in-ng");
    if (!list.length){
      const bar = document.getElementById("submitbar"); if (bar) bar.remove();
      finish(false, `<span class="why">「${esc(c)}」で始まる下の句はありません。正しくは「${esc(kanaHead(h.h))}」。</span>` + kamiAnswerHtml(h));
      return;
    }
    const opts = shuffle(list).map(x => ({v:String(x.n), h:esc(x.s)}));
    document.getElementById("cands").innerHTML =
      `<div class="sectitle" style="margin-bottom:8px;">「${esc(c)}」で始まる下の句　${list.length}枚</div>${group("main", opts)}`;
    bindGroups(["main"]);
    onSubmit(sel => {
      paintGroup("main", list.some(x => x.n === h.n) ? String(h.n) : [], sel.main);
      const ok = sel.main === String(h.n);
      finish(ok, (ok ? "" : list.some(x => x.n === h.n) ? "" :
        `<span class="why">最初の1字がちがいます。正しくは「${esc(kanaHead(h.h))}」。</span>`) + kamiAnswerHtml(h));
    });
  };
  tapBind(cb, go);
  tapBind(document.getElementById("skip"), () => {
    if (state.answered) return;
    inp.disabled = true; cb.disabled = true;
    const sk = document.getElementById("skip"); if (sk) sk.closest(".actions").remove();
    const bar = document.getElementById("submitbar"); if (bar) bar.remove();
    document.getElementById("cands").innerHTML = "";
    finish(false, `<span class="why">スキップしました。最初の1字は「${esc(h.h)}」。</span>` + kamiAnswerHtml(h));
  });
  inp.addEventListener("keydown", e => { if (e.key === "Enter" && !e.isComposing){ e.preventDefault(); e.stopPropagation(); go(); } });
}

/* --- 早押しモード --- */
function rKd(q){
  const h = q.h, chars = [...h.y];
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="label">上の句が1字ずつ現れます。分かったら「止める」（Enter／スペースでも可）</div>
      <p class="body kreveal" id="rev" aria-live="polite"></p>
      <div class="actions" style="margin-top:12px;"><button class="btn primary" id="stop">止める</button></div>
    </div>
    <div id="cands"></div>`);
  const rev = document.getElementById("rev");
  let pos = 0, shown = 0;                       // pos＝chars の位置、shown＝表示した仮名の数（空白を除く）
  const step = () => {
    while (pos < chars.length && /[\s　]/.test(chars[pos])) { rev.textContent += chars[pos++]; }
    if (pos >= chars.length){ clearInterval(state.rev); state.rev = null; return; }
    rev.textContent += chars[pos++]; shown++;
    while (pos < chars.length && /[\s　]/.test(chars[pos])) { rev.textContent += chars[pos++]; }
    if (pos >= chars.length){ clearInterval(state.rev); state.rev = null; }
  };
  step();
  state.rev = setInterval(step, KSPEED[kspeed].ms);
  state.revealing = true;
  const stop = () => {
    if (!state.revealing) return;
    state.revealing = false;
    if (state.rev){ clearInterval(state.rev); state.rev = null; }
    const at = shown, full = h.yy.length;
    const sb = document.getElementById("stop"); if (sb) sb.closest(".actions").remove();
    /* 選択肢：上の句の書き出しが似ている歌（友札）を優先して3首 */
    const pre = x => { let c = 0; while (c < h.yy.length && h.yy[c] === x.yy[c]) c++; return c; };
    const others = shuffle(KAMI.filter(x => x.n !== h.n)).sort((a,b) => pre(b) - pre(a)).slice(0,3);
    const opts = shuffle([h, ...others]).map(x => ({v:String(x.n), h:esc(x.s)}));
    document.getElementById("cands").innerHTML =
      `<div class="sectitle" style="margin-bottom:8px;">${at}字目で止めました。下の句は</div>${group("main", opts)}`;
    bindGroups(["main"]);
    onSubmit(sel => {
      paintGroup("main", String(h.n), sel.main);
      const ok = sel.main === String(h.n);
      const got = !ok ? 0 : at <= h.kim ? 3 : at < full ? 2 : 1;
      rev.textContent = h.y;
      finish(ok, kamiAnswerHtml(h,
        `<span class="note">決まり字「${esc(h.yy.slice(0,h.kim))}」（${h.kim}字）　あなたは${at}字目で回答${ok ? `　→ ${got}点` : ""}</span>`),
        got, 3);
    });
  };
  state.stopReveal = stop;
  tapBind(document.getElementById("stop"), stop);
}
function startYgtSec(i){
  const t = YGT[i];
  state = newState({area:"yogen", kind:"set", ygt:i, title:t.g, key:`yogen-t${i}`,
                    queue: shuffle(t.units).map(u => ({t:"conj", u}))});
  renderQuestion();
}
function startYgSec(gi){
  const g = YGQ[gi];
  state = newState({area:"yogen", kind:"set", secId:gi, title:g.g, key:`yogen-${gi}`,
                    queue: shuffle(g.qs).map(q => jq(g.g, q))});
  renderQuestion();
}
function startYgExam(){
  state = newState({area:"yogen", kind:"exam", title:"通しテスト", key:"yogen-exam",
                    queue: drawByPoints(YG_ALL, EXAM_N)});
  renderQuestion();
}
function drawByPoints(all, pts){
  const q = []; let n = 0;
  for (const x of shuffle(all)){
    if (n >= pts) break;
    q.push(jq(x.g, x.d)); n += x.d.parts.length;
  }
  return q;
}
function startJdExam(){
  state = newState({area:"jodo", kind:"exam", title:"通しテスト", key:"jodo-exam",
                    queue: drawByPoints(JD_ALL, EXAM_N)});
  renderQuestion();
}
function vq(word){ return {t:"vocab", w:word}; }
function wq(sec, item){ return {t:sec.type, d:item, sec:sec.name}; }
function wakaPts(sec){ return sec.data.reduce((n,d) => n + (d.pairs ? d.pairs.length : 1), 0); }

function newState(extra){
  clearTimer();
  return Object.assign({i:0, correct:0, points:0, missed:[], answered:false, timer:null, canSkipAt:0, sel:{}}, extra);
}
function startGoiSet(i){
  state = newState({area:"goi", kind:"set", setIndex:i, title:`第${KANSUJI[i]}集`, key:`goi-${vmode}-${i}`,
                    queue: shuffle(SETS[i]).map(vq)});
  renderQuestion();
}
function startGoiExam(){
  state = newState({area:"goi", kind:"exam", title:"通しテスト", key:`goi-${vmode}-exam`,
                    queue: shuffle(WORDS).slice(0,EXAM_N).map(vq)});
  renderQuestion();
}
function startWakaSec(id){
  const s = WAKA_SECTIONS.find(x => x.id === id);
  state = newState({area:"waka", kind:"set", secId:id, title:s.name, key:`waka-${id}`,
                    queue: shuffle(s.data).map(d => wq(s,d))});
  renderQuestion();
}
function startWakaExam(){
  let all = [];
  WAKA_SECTIONS.forEach(s => s.data.forEach(d => all.push(wq(s,d))));
  state = newState({area:"waka", kind:"exam", title:"通しテスト", key:"waka-exam",
                    queue: shuffle(all).slice(0,EXAM_N)});
  renderQuestion();
}
function startReview(){
  state = newState({area:state.area, kind:"review", secId:state.secId, setIndex:state.setIndex, ygt:state.ygt, hk:state.hk, kset:state.kset,
                    from:state.kind, title:"復習", queue: shuffle(state.missed)});
  renderQuestion();
}

/* ==================== 出題 ==================== */
function frame(inner){
  const total = state.queue.length;
  return `
    <div class="fade" style="display:flex;flex-direction:column;gap:16px;">
      <div class="bar">
        <span>${esc(state.title)}</span>
        <span class="count">${state.i + 1} / ${total}</span>
      </div>
      <div class="track"><i style="width:${(state.i/total)*100}%"></i></div>
      ${inner}
      <div class="actions" id="submitbar"><button class="btn primary" id="submit" disabled>解答する</button></div>
      <div id="after"></div>
    </div>`;
}
function group(name, items, wordCls){
  return `<div class="choices" data-group="${name}">${items.map((c,k) =>
    `<button class="choice" data-v="${esc(c.v)}" data-k="${k}">
       <span class="mark">${k+1}</span>
       <span class="word${wordCls ? " " + wordCls : ""}">${c.h}</span>
     </button>`).join("")}</div>`;
}

/* 選択：確定するまで何度でも選び直せる */
function bindGroups(need, multi){
  state.sel = {}; state.need = need; multi = multi || [];
  stage.querySelectorAll("[data-group]").forEach(gEl => {
    const name = gEl.dataset.group;
    gEl.querySelectorAll(".choice, .gap, .chip").forEach(b => b.addEventListener("click", ev => {
      ev.stopPropagation();
      if (state.answered) return;
      if (multi.includes(name)){
        b.classList.toggle("on");
        const vs = [...gEl.querySelectorAll(".on")].map(x => x.dataset.v);
        if (vs.length) state.sel[name] = vs; else delete state.sel[name];
      } else {
        gEl.querySelectorAll(".on").forEach(x => x.classList.remove("on"));
        b.classList.add("on");
        state.sel[name] = b.dataset.v;
      }
      gEl.querySelectorAll(".gap").forEach(x => { x.textContent = x.classList.contains("on") ? "／" : "・"; });
      document.getElementById("submit").disabled = !state.need.every(n => state.sel[n] !== undefined);
    }));
  });
}
function tapBind(el, fn){
  if (!el) return;
  const go = ev => {
    if (ev.cancelable) ev.preventDefault();
    ev.stopPropagation();
    fn(ev);
  };
  el.addEventListener("pointerdown", go);
  el.addEventListener("click", go);
}
function onSubmit(fn){
  const btn = document.getElementById("submit");
  tapBind(btn, () => {
    if (state.answered || btn.disabled) return;
    if (document.activeElement && document.activeElement.blur) document.activeElement.blur();
    const bar = document.getElementById("submitbar");
    if (bar) bar.remove();
    fn(state.sel);
  });
}
function paintGroup(name, right, picked){
  const R = [].concat(right).map(String), P = [].concat(picked === undefined ? [] : picked).map(String);
  stage.querySelectorAll(`[data-group="${name}"] .choice, [data-group="${name}"] .chip`).forEach(b => {
    const v = b.dataset.v, chip = b.classList.contains("chip");
    b.disabled = true; b.classList.remove("on");
    if (R.includes(v)) b.classList.add(chip ? (P.includes(v) ? "right" : "miss") : "is-right");
    else if (P.includes(v)) b.classList.add(chip ? "bad" : "is-wrong");
    else if (!chip) b.classList.add("is-dim");
  });
}

function renderQuestion(){
  clearTimer();
  state.answered = false; state.sel = {}; state.need = [];
  const q = state.queue[state.i];
  ({vocab:rVocab, kugire:rKugire, kake:rKake, lead:rLead, jo:rJo, engo:rEngo, tech:rTech, jd:rJd,
    conj:rConj, imi:rImi, kijun:rKijun, hk:rHk, ka:rKa, kd:rKd})[q.t](q);
  if (q.d && q.d.n){
    const pr = stage.querySelector(".prompt");
    if (pr) pr.insertAdjacentHTML("afterbegin", `<div class="src">百人一首 ${q.d.n}番</div>`);
  }
  window.scrollTo(0, 0);
}

/* --- 語彙 --- */
function rVocab(q){
  const w = q.w;
  const pool = setOfWord(w).filter(x => x.n !== w.n);
  const opts = shuffle([w, ...shuffle(pool).slice(0,3)]).map(x => ({v:String(x.n), h:esc(x.w)}));
  const body = vmode === "cloze"
    ? esc(w.s).replace("［　］", '<span class="hl">［　　］</span>')
    : esc(w.m);
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="label">${VMODES[vmode].prompt}</div>
      <p class="body">${body}</p>
    </div>
    ${group("main", opts)}`);
  bindGroups(["main"]);
  onSubmit(sel => {
    paintGroup("main", w.n, sel.main);
    const extra = vmode === "cloze"
      ? `<span class="filled">${esc(w.s).replace("［　］", "<em>"+esc(w.w)+"</em>")}</span>` : "";
    finish(Number(sel.main) === w.n, `${extra}<span class="gloss"><b>${esc(w.w)}</b>${w.y ? "（"+w.y+"）" : ""}　${esc(w.m)}</span>`);
  });
}

/* --- 句切れ：切れ目と根拠を選んでから解答 --- */
function rKugire(q){
  const d = q.d;
  let waka = '<p class="waka" data-group="gap">';
  d.k.forEach((ku,i) => {
    waka += `<span class="ku">${esc(ku)}</span>`;
    if (i < 4) waka += `<button class="gap" data-v="${i}" aria-label="${i+1}句と${i+2}句の間">・</button>`;
  });
  waka += "</p>";
  const why = KUGIRE_WHY.map(x => ({v:x.m, h:`${x.m}　<small>${x.t}</small>`}));
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="label">句切れの位置をタップ</div>
      ${waka}
    </div>
    <div class="sectitle">そう判断した根拠は</div>
    ${group("why", why)}`);
  bindGroups(["gap","why"]);
  onSubmit(sel => {
    stage.querySelectorAll(".gap").forEach(x => {
      x.disabled = true; x.classList.remove("on");
      const g = Number(x.dataset.v);
      if (g === d.at){ x.classList.add("ansmark"); x.textContent = "／"; }
      else if (String(g) === sel.gap){ x.classList.add("ng"); x.textContent = "／"; }
      else x.textContent = "・";
    });
    paintGroup("why", d.m, sel.why);
    finish(Number(sel.gap) === d.at && sel.why === d.m,
      `<span class="gloss"><b>${KUGIRE_NAME[d.at]}</b>　${d.m}　${esc(d.w)}</span>`);
  });
}

/* --- 掛詞：傍線なし。「○と○」をキーボード入力（順序は問わない） --- */
const KAZU = ["","一","二","三","四"];
function kakeHit(list, v){ return v !== "" && list.some(x => normIn(x) === v); }
function rKake(q){
  const d = q.d, n = d.pairs.length;
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="label">この歌に用いられている掛詞を「○と○」の形で書く${n > 1 ? `（${KAZU[n]}組あります。順序は問いません）` : ""}</div>
      <p class="body">${esc(d.p)}</p>
    </div>
    <div class="kakelist">
      ${d.pairs.map((_,i) => `
        <div class="kakerow">
          <input class="iin" id="x${i}" type="text" autocomplete="off" autocapitalize="off" autocorrect="off"
                 spellcheck="false" aria-label="${i+1}組目の意味その一">
          <span class="to mincho">と</span>
          <input class="iin" id="y${i}" type="text" autocomplete="off" autocapitalize="off" autocorrect="off"
                 spellcheck="false" aria-label="${i+1}組目の意味その二">
          <span class="fb" id="kf${i}"></span>
        </div>`).join("")}
    </div>`);
  const ins = [...stage.querySelectorAll(".kakerow .iin")];
  const sub = document.getElementById("submit");
  sub.disabled = false;
  const tally = () => {
    const m = ins.filter(x => x.value.trim() === "").length;
    sub.textContent = m ? `解答する（未記入 ${m}）` : "解答する";
  };
  tally();
  ins.forEach((x,i) => {
    x.addEventListener("input", tally);
    x.addEventListener("keydown", e => {
      if (e.key === "Enter"){
        e.preventDefault();
        if (i < ins.length - 1) ins[i+1].focus();
        else { x.blur(); sub.click(); }
      }
    });
  });
  ins[0].focus();
  onSubmit(() => {
    const left = d.pairs.slice();
    let got = 0, fb = "";
    d.pairs.forEach((_,i) => {
      const xi = document.getElementById("x" + i), yi = document.getElementById("y" + i);
      const a = normIn(xi.value), b = normIn(yi.value);
      const hit = left.findIndex(p => (kakeHit(p.x, a) && kakeHit(p.y, b)) || (kakeHit(p.y, a) && kakeHit(p.x, b)));
      const ok = hit >= 0;
      if (ok){ got++; left.splice(hit,1); }
      [xi,yi].forEach(el => {
        el.disabled = true;
        el.classList.add(ok ? "in-ok" : "in-ng");
        if (el.value.trim() === "") el.value = "未記入";
      });
      document.getElementById("kf" + i).innerHTML = ok
        ? '<span class="mk ok">○</span>' : '<span class="mk ng">×</span>';
    });
    d.pairs.forEach(p => {
      fb += `<span class="gloss"><b>${esc(p.k)}</b>　……　${esc(p.x[0])} と ${esc(p.y[0])}</span>`;
      if (p.note) fb += `<span class="note">※${esc(p.note)}</span>`;
    });
    finish(got === n, fb, got, n);
  });
}

/* --- 枕詞 --- */
function rLead(q){
  const d = q.d;
  const opts = shuffle([d.ans, ...d.d]).map(x => ({v:x, h:esc(x)}));
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="label">傍線部の枕詞が導いている語は</div>
      <p class="body">${mark(d.p,"hl")}</p>
    </div>
    ${group("main", opts)}`);
  bindGroups(["main"]);
  onSubmit(sel => {
    paintGroup("main", d.ans, sel.main);
    finish(sel.main === d.ans,
      `<span class="gloss">導いている語　<b>${esc(d.ans)}</b></span>` +
      (d.note ? `<span class="note">※${esc(d.note)}</span>` : ""));
  });
}

/* --- 序詞：導く語と基準を選んでから解答 --- */
function rJo(q){
  const d = q.d;
  const words = shuffle([d.ans, ...d.d]).map(x => ({v:x, h:esc(x)}));
  const why = JO_WHY.map(x => ({v:x.m, h:`${x.m}　<small>${x.t}</small>`}));
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="label">網掛けの序詞が導いている語と、序詞と判断する基準を選ぶ</div>
      <p class="body">${mark(d.p,"jo")}</p>
    </div>
    <div class="sectitle">導いている語</div>
    ${group("word", words)}
    <div class="sectitle">判断する基準</div>
    ${group("why", why)}`);
  bindGroups(["word","why"]);
  onSubmit(sel => {
    paintGroup("word", d.ans, sel.word);
    paintGroup("why", d.m, sel.why);
    finish(sel.word === d.ans && sel.why === d.m,
      `<span class="gloss">導いている語　<b>${esc(d.ans)}</b>　／　${d.m}　${esc(d.w)}</span>` +
      (d.note ? `<span class="note">※${esc(d.note)}</span>` : ""));
  });
}

/* --- 縁語：複数選択 --- */
function rEngo(q){
  const d = q.d;
  const chips = shuffle([...d.e, ...d.x]);
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="label">中心語の縁語をすべて選ぶ</div>
      <p class="body">${esc(d.p)}</p>
      <p class="sub">中心語　<b>${esc(d.c)}</b></p>
    </div>
    <div class="chips" data-group="chips">${chips.map(c => `<button class="chip" data-v="${esc(c)}">${esc(c)}</button>`).join("")}</div>`);
  bindGroups(["chips"], ["chips"]);
  onSubmit(sel => {
    const picked = sel.chips || [];
    paintGroup("chips", d.e, picked);
    const ok = picked.length === d.e.length && d.e.every(x => picked.includes(x));
    finish(ok, `<span class="gloss"><b>${esc(d.c)}</b>　……　${d.e.map(esc).join("・")}</span>`);
  });
}

/* --- 修辞技法の判別 --- */
function rTech(q){
  const d = q.d;
  const opts = shuffle([d.ans, ...d.d]).map(x => ({v:x, h:esc(x)}));
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="label">この和歌に用いられている修辞技法は</div>
      <p class="body">${esc(stripMark(d.p))}</p>
    </div>
    ${group("main", opts)}`);
  bindGroups(["main"]);
  onSubmit(sel => {
    paintGroup("main", d.ans, sel.main);
    finish(sel.main === d.ans, `<span class="gloss"><b>${esc(d.ans)}</b>　${esc(d.w)}</span>`);
  });
}

/* --- 助動詞：本文は全文、選択肢は原典の順のまま --- */
function jdMark(t){
  return esc(t)
    .replace(/【(.*?)】/g, '<span class="bs">$1</span>')
    .replace(/〈(.*?)〉/g, '<span class="lb">$1</span>')
    .replace(/《(.*?)》/g, '<span class="box">$1</span>')
    .replace(/\n/g, "<br>");
}
function jdAnswer(p){ return Array.isArray(p.a) ? p.a : [p.a]; }
function jdPartFeedback(p, ok, showNo){
  const ans = jdAnswer(p);
  const txt = ans.map(i => p.opts[i-1].replace(/[【】]/g, "")).join("／");
  return `<div class="partfb ${ok ? "ok" : "ng"}">
    <span class="gloss">${showNo ? `<span class="pno">問${esc(p.no)}　${ok ? "○" : "×"}</span>` : ""}正答　<b>${ans.join("・")}</b>　${esc(txt)}</span>
    <span class="why">${jdMark(p.why)}</span></div>`;
}
function rJd(q){
  const d = q.d, many = d.parts.length > 1;
  const partHtml = d.parts.map((p,k) => `
    <div class="part">
      ${many ? `<div class="parthead"><span class="pno">問${esc(p.no)}</span>${esc(p.q)}</div>` : ""}
      ${p.multi ? `<div class="sectitle">あてはまるものをすべて選ぶ</div>` : ""}
      ${group("p"+k, p.opts.map((o,i) => ({v:String(i+1), h:jdMark(o)})), "sent")}
    </div>`).join("");
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="src">問${esc(d.no)}　${esc(d.src)}${many ? `　（枝問${d.parts.length}）` : ""}</div>
      ${many ? "" : `<p class="qtext">${esc(d.parts[0].q)}</p>`}
      <p class="body long">${jdMark(d.body)}</p>
    </div>
    ${partHtml}`);
  bindGroups(d.parts.map((_,k) => "p"+k), d.parts.map((p,k) => p.multi ? "p"+k : null).filter(Boolean));
  onSubmit(sel => {
    let got = 0, fb = "";
    d.parts.forEach((p,k) => {
      const ans = jdAnswer(p);
      const picked = [].concat(sel["p"+k]).map(Number);
      paintGroup("p"+k, ans, picked);
      const ok = picked.length === ans.length && ans.every(x => picked.includes(x));
      if (ok) got++;
      fb += jdPartFeedback(p, ok, many);
    });
    finish(got === d.parts.length, fb, got, d.parts.length);
  });
}

/* ==================== 助動詞の稽古（活用表・意味・識別基準） ==================== */
const KEI6 = ["未然形","連用形","終止形","連体形","已然形","命令形"];
const NONE = ["○","〇","◯","×","✕","なし","無し","ー","-","―","‐","–"];
function normIn(s){
  s = String(s == null ? "" : s).trim()
      .replace(/[\s　・･、，,．。\/／|｜･･]/g, "")
      .replace(/[Ａ-Ｚａ-ｚ０-９]/g, c => String.fromCharCode(c.charCodeAt(0) - 0xFEE0));
  return s.replace(/[ァ-ヶ]/g, c => String.fromCharCode(c.charCodeAt(0) - 0x60));
}
function matchCell(acc, val){
  const v = normIn(val);
  if (acc.length === 1 && acc[0] === "○") return NONE.includes(String(val).trim()) || v === "";
  const S = acc.map(normIn);
  if (S.includes(v)) return true;
  for (const a of S) for (const b of S) if (a !== b && v === a + b) return true;
  return false;
}
function showAcc(acc){ return acc.join("・"); }

/* --- ① 活用表（二形あるものは 左＝補助活用／右＝本活用 の二列） --- */
function rConj(q){
  const u = q.u, two = !!u.conj2;
  const cells = [];   // {id, acc}
  const rows = KEI6.map((k,i) => {
    const last = i === 5 ? " last" : "";
    if (two){
      const [ho, hon] = u.conj2[i];
      cells.push({id:"a"+i, acc:ho}, {id:"b"+i, acc:hon});
      return `<div class="ck${last}">${k}</div>
        <div class="cv${last}"><input class="cin" id="a${i}" type="text" aria-label="${k} 補助活用"
          autocomplete="off" autocapitalize="off" autocorrect="off" spellcheck="false"><span class="fb" id="fa${i}"></span></div>
        <div class="cv${last}"><input class="cin" id="b${i}" type="text" aria-label="${k} 本活用"
          autocomplete="off" autocapitalize="off" autocorrect="off" spellcheck="false"><span class="fb" id="fb${i}"></span></div>`;
    }
    cells.push({id:"c"+i, acc:u.conj[i]});
    return `<div class="ck${last}">${k}</div>
      <div class="cv${last}"><input class="cin" id="c${i}" type="text" aria-label="${k}"
        autocomplete="off" autocapitalize="off" autocorrect="off" spellcheck="false"><span class="fb" id="fc${i}"></span></div>`;
  }).join("");
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="src">${esc(u.name)}　${esc(u.kata)}</div>
      <div class="label">活用表を埋める（その形が無いときは ○ ／ 二形あるときは「こ・こよ」でも「こ こよ」でも可）</div>
      ${u.hint ? `<div class="hint">${esc(u.hint)}</div>` : ""}
      <div class="conjtable${two ? " two" : ""}">
        ${two ? '<div class="hd"></div><div class="hd">補助活用</div><div class="hd">本活用</div>' : ""}
        ${rows}
      </div>
    </div>`);
  const ins = cells.map(c => document.getElementById(c.id));
  const sub = document.getElementById("submit");
  sub.disabled = false;
  const tally = () => {
    const n = ins.filter(x => x.value.trim() === "").length;
    sub.textContent = n ? `解答する（未記入 ${n}）` : "解答する";
  };
  tally();
  ins.forEach((x,i) => {
    x.addEventListener("input", tally);
    x.addEventListener("keydown", e => {
      if (e.key === "Enter"){
        e.preventDefault();
        if (i < ins.length - 1) ins[i+1].focus();
        else { x.blur(); sub.click(); }
      }
    });
  });
  ins[0].focus();
  onSubmit(() => {
    let got = 0;
    cells.forEach((c,i) => {
      const blank = ins[i].value.trim() === "";
      const ok = matchCell(c.acc, ins[i].value);
      if (ok) got++;
      ins[i].disabled = true;
      ins[i].classList.add(ok ? "in-ok" : "in-ng");
      if (blank) ins[i].value = ok ? "○" : "未記入";
      document.getElementById("f" + c.id).innerHTML = ok
        ? '<span class="mk ok">○</span>' : '<span class="mk ng">×</span>';
    });
    const line = two
      ? KEI6.map((k,i) => `${k.replace("形","")}：${showAcc(u.conj2[i][1])}（補助 ${showAcc(u.conj2[i][0])}）`).join("　／　")
      : KEI6.map((k,i) => `${k.replace("形","")}：${showAcc(u.conj[i])}`).join("　／　");
    finish(got === cells.length,
      `<span class="gloss"><b>${esc(u.name)}</b>　${esc(u.kata)}</span>
       <span class="why">${esc(line)}</span>`,
      got, cells.length);
  });
}

/* --- ② 意味 --- */
function rImi(q){
  const u = q.u, n = u.meanings.length;
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="src">${esc(u.name)}　${esc(u.kata)}</div>
      <div class="label">この助動詞がもつ意味を書く（順序は問いません）</div>
      <div class="imilist">
        ${u.meanings.map((m,i) => `<label class="cell wide">
           <span class="ck">${i+1}</span>
           <input class="iin" id="i${i}" type="text" autocomplete="off" autocapitalize="off"
                  autocorrect="off" spellcheck="false" aria-label="意味${i+1}">
           <span class="fb" id="g${i}"></span>
         </label>`).join("")}
      </div>
    </div>`);
  const ins = [...stage.querySelectorAll(".iin")];
  const sub = document.getElementById("submit");
  sub.disabled = false;
  const tally = () => {
    const n = ins.filter(x => x.value.trim() === "").length;
    sub.textContent = n ? `解答する（未記入 ${n}）` : "解答する";
  };
  tally();
  ins.forEach((x,i) => {
    x.addEventListener("input", tally);
    x.addEventListener("keydown", e => {
      if (e.key === "Enter"){
        e.preventDefault();
        if (i < ins.length - 1) ins[i+1].focus();
        else { x.blur(); sub.click(); }
      }
    });
  });
  ins[0].focus();
  onSubmit(() => {
    const left = u.meanings.slice();
    let got = 0;
    ins.forEach((x,i) => {
      const v = normIn(x.value);
      const hit = v === "" ? -1 : left.findIndex(m => m.acc.some(a => normIn(a) === v));
      x.disabled = true;
      if (hit < 0 && x.value.trim() === "") x.value = "未記入";
      if (hit >= 0){
        got++; left.splice(hit,1);
        x.classList.add("in-ok");
        document.getElementById("g"+i).innerHTML = '<span class="mk ok">○</span>';
      } else {
        x.classList.add("in-ng");
        document.getElementById("g"+i).innerHTML = '<span class="mk ng">×</span>';
      }
    });
    finish(got === n,
      `<span class="gloss"><b>${esc(u.name)}</b>の意味　${u.meanings.map(m => m.n).join("・")}</span>`,
      got, n);
  });
}

/* --- ③ 識別基準 --- */
function rKijun(q){
  const u = q.u;
  const parts = u.meanings.map((m,k) => {
    const others = shuffle(u.pool.filter(x => x !== m.k)).slice(0,3);
    return {m, opts: shuffle([m.k, ...others])};
  });
  stage.innerHTML = frame(`
    <div class="prompt">
      <div class="src">${esc(u.name)}　${esc(u.kata)}</div>
      <div class="label">それぞれの意味を見分ける基準は</div>
      <p class="body">${u.meanings.map(m => esc(m.n)).join("　／　")}</p>
    </div>
    ${parts.map((p,k) => `
      <div class="part">
        <div class="parthead"><span class="pno">${esc(p.m.n)}</span>と判断する基準は</div>
        ${group("p"+k, p.opts.map((o,i) => ({v:o, h:esc(o)})), "sent")}
      </div>`).join("")}`);
  bindGroups(parts.map((_,k) => "p"+k));
  onSubmit(sel => {
    let got = 0, fb = "";
    parts.forEach((p,k) => {
      const ok = sel["p"+k] === p.m.k;
      if (ok) got++;
      paintGroup("p"+k, p.m.k, sel["p"+k]);
      fb += `<div class="partfb ${ok ? "ok" : "ng"}">
        <span class="gloss"><span class="pno">${esc(p.m.n)}　${ok ? "○" : "×"}</span>${esc(p.m.k)}</span></div>`;
    });
    finish(got === parts.length, fb, got, parts.length);
  });
}


/* ==================== 採点と送り ==================== */
/* 正解：1秒で自動送り（タップで即送り）　誤答：「次の問題へ」を押すまで止める */
function finish(ok, html, got, pts){
  if (state.answered) return;
  state.answered = true;
  if (pts === undefined){ pts = 1; got = ok ? 1 : 0; }
  state.correct += got; state.points += pts;
  if (!ok) state.missed.push(state.queue[state.i]);
  const last = state.i === state.queue.length - 1;
  const auto = ok && state.area !== "kami";   // 百人一首 上の句→下の句は、正解でも自動で進めない
  document.getElementById("after").insertAdjacentHTML("beforeend", `
    <div class="verdict ${ok ? "ok" : "ng"} fade">
      <span class="head mincho">${ok ? "正解" : "誤答"}${pts > 1 ? `<span class="tally">${got} / ${pts}</span>` : ""}${auto ? '<span class="tap">タップで次へ</span>' : ""}</span>
      ${html}
      ${auto
        ? `<div class="countdown" style="--dur:1000ms"><i></i></div>`
        : `<div class="actions" style="margin-top:10px;"><button class="btn primary" id="next">${last ? "結果を見る" : "次の問題へ"}</button></div>`}
    </div>`);
  const v = stage.querySelector(".verdict");
  const reduce = window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  if (v && v.scrollIntoView) v.scrollIntoView({block:"nearest", behavior: reduce ? "auto" : "smooth"});
  if (auto){
    const bar = stage.querySelector(".countdown");
    if (bar) requestAnimationFrame(() => bar.classList.add("run"));
    state.canSkipAt = Date.now() + 350;
    state.timer = setTimeout(advance, 1000);
  } else {
    tapBind(document.getElementById("next"), () => advance());
  }
}
function clearTimer(){
  if (state && state.timer){ clearTimeout(state.timer); state.timer = null; }
  if (state && state.rev){ clearInterval(state.rev); state.rev = null; }
  if (state) state.revealing = false;
}
function advance(){
  clearTimer();
  if (!state || !state.answered) return;
  if (state.i === state.queue.length - 1) renderResult();
  else { state.i++; renderQuestion(); }
}
/* 正解時のみ、画面タップで待ち時間を飛ばす */
document.addEventListener("click", () => {
  if (state && state.answered && state.timer && Date.now() >= state.canSkipAt) advance();
});

/* ==================== 結果 ==================== */
function missLabel(q){
  if (q.t === "vocab") return {w:q.w.w, m:q.w.m};
  if (q.t === "conj")  return {w:`${q.u.name}　活用表`, m:KEI6.map((k,i) => k.replace("形","") + "：" +
      (q.u.conj2 ? showAcc(q.u.conj2[i][1]) + "／" + showAcc(q.u.conj2[i][0]) : showAcc(q.u.conj[i]))).join("　")};
  if (q.t === "ka" || q.t === "kd") return {w:`${q.h.n}番　${q.h.a}`, m:`${q.h.k}　／　${q.h.s}`};
  if (q.t === "hk")    return {w:`${q.h.n}番　${q.h.a}`, m:q.h.w.map((w,k) => `${MARU[k]}${w[0]}：${w[2] === "動詞" ? (/変格/.test(w[5]) ? w[5] : w[3]+"行"+w[5]) : w[5]}・${w[4]}`).join("　")};
  if (q.t === "imi")   return {w:`${q.u.name}　意味`, m:q.u.meanings.map(m => m.n).join("・")};
  if (q.t === "kijun") return {w:`${q.u.name}　識別基準`, m:q.u.meanings.map(m => m.n + "＝" + m.k).join("／")};
  const d = q.d;
  if (q.t === "kugire") return {w:KUGIRE_NAME[d.at] + "　" + d.m, m:d.k.join("　")};
  if (q.t === "kake")   return {w:d.pairs.map(p => `${p.k}＝${p.x[0]}と${p.y[0]}`).join("　"), m:d.p};
  if (q.t === "lead")   return {w:d.ans, m:stripMark(d.p)};
  if (q.t === "jo")     return {w:d.ans + "　／　" + d.m, m:stripMark(d.p)};
  if (q.t === "engo")   return {w:d.c + "　……　" + d.e.join("・"), m:d.p};
  if (q.t === "jd"){
    const ans = d.parts.map(p => (d.parts.length > 1 ? p.no + "：" : "") + jdAnswer(p).join("・")).join("　");
    return {w:`問${d.no}　${d.src}　正答 ${ans}`, m:stripMark(d.body).replace(/[〈〉]/g, "")};
  }
  return {w:d.ans, m:stripMark(d.p)};
}
function renderResult(){
  clearTimer();
  const total = state.points, score = state.correct;
  const isExam = state.kind === "exam";
  const passed = isExam && score >= Math.ceil(total * 0.9);
  if (state.kind !== "review") recordBest(state.key, score);

  const miss = state.missed.length ? `
    <div style="display:flex;flex-direction:column;gap:8px;">
      <div class="sectitle">取りこぼし</div>
      <div class="misslist">${state.missed.map(q => {
        const L = missLabel(q);
        return `<div class="missrow"><span class="w mincho">${esc(L.w)}</span><span class="m">${esc(L.m)}</span></div>`;
      }).join("")}</div>
    </div>` : `<p class="sectitle">取りこぼしはございません。</p>`;

  stage.innerHTML = `
    <div class="fade" style="display:flex;flex-direction:column;gap:18px;">
      <div class="score ${passed ? "pass" : ""}">
        ${isExam ? `<div class="stamp mincho ${passed?"y":"n"}">${passed?"合格":"不合格"}</div>` : ""}
        <div class="n mincho">${score}<small> / ${total}</small></div>
        <div class="caption">${esc(state.title)}${isExam ? `　9割（${Math.ceil(total*0.9)}点）以上で合格` : ""}</div>
      </div>
      ${miss}
      <div class="actions">
        ${state.missed.length ? `<button class="btn primary" id="review">間違えた分だけ復習</button>` : ""}
        <button class="btn" id="again">${isExam ? "もう一度（別の20問）" : "もう一度"}</button>
        <button class="btn" id="list">一覧へ戻る</button>
      </div>
    </div>`;

  const rv = document.getElementById("review");
  if (rv) rv.addEventListener("click", startReview);
  document.getElementById("again").addEventListener("click", () => {
    const wasExam = isExam || state.from === "exam";
    if (state.area === "goi") wasExam ? startGoiExam() : startGoiSet(state.setIndex);
    else if (state.area === "waka") wasExam ? startWakaExam() : startWakaSec(state.secId);
    else if (state.area === "waka2") startWaka2();
    else if (state.area === "kami") startKami(state.kset);
    else if (state.area === "hyaku") startHkSec(state.hk);
    else if (state.area === "yogen") wasExam ? startYgExam()
         : (state.ygt != null ? startYgtSec(state.ygt) : startYgSec(state.secId));
    else if (state.area === "kiso") startKisoSet();
    else if (state.area === "keigo") startKgSec(state.secId);
    else wasExam ? startJdExam() : startJdSec(state.secId);
  });
  document.getElementById("list").addEventListener("click", () =>
    ({goi:renderGoiHome, waka:renderWakaHome, yogen:renderYogenHome,
      jodo:renderJodoHome, keigo:renderKeigoHome, kiso:renderHome, waka2:renderHome, hyaku:renderHkHome, kami:renderKamiHome})[state.area]());
}

/* ==================== キーボード ==================== */
/* 数字キーで選択、Enterで「解答する」／「次の問題へ」 */
document.addEventListener("keydown", e => {
  if (!state) return;
  if (state.revealing && (e.key === "Enter" || e.key === " ")){ e.preventDefault(); state.stopReveal(); return; }
  if (!state.answered && /^[1-9]$/.test(e.key)){
    const b = stage.querySelectorAll(".choice:not(:disabled), .chip:not(:disabled)")[Number(e.key) - 1];
    if (b){ e.preventDefault(); b.click(); }
  } else if (e.key === "Enter"){
    const s = document.getElementById("submit"), n = document.getElementById("next");
    if (!state.answered && s && !s.disabled){ e.preventDefault(); s.click(); }
    else if (n){ e.preventDefault(); n.click(); }
    else if (state.answered && state.timer){ e.preventDefault(); advance(); }
  }
});

/* 見出しを押すとトップページへ戻る */
(function(){
  const brand = document.getElementById("brand");
  const go = e => { e.stopPropagation(); clearTimer(); renderHome(); };
  brand.addEventListener("click", go);
  brand.addEventListener("keydown", e => { if (e.key === "Enter" || e.key === " ") go(e); });
})();

renderHome();
</script>


</body>
</html>
