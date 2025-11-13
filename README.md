<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>🎉生日快乐 WXY🎂</title>
  <style>
    *{margin:0;padding:0;box-sizing:border-box;}
    html,body{
      height:100%;
      width:100%;
      overflow:hidden;
      font-family:"PingFang SC","Microsoft YaHei",sans-serif;
      background:linear-gradient(135deg,#fde2e4,#fad2e1,#c5dedd,#dbe7e4);
    }

    .container{
      position:relative;
      width:100%;
      height:100%;
      display:flex;
      align-items:center;
      justify-content:center;
      flex-direction:column;
      text-align:center;
      color:#333;
      padding:20px;
    }

    h1{
      font-size:2.2rem;
      color:#e36c6c;
      animation:fadeInDown 1.5s ease forwards;
    }

    .text{
      margin-top:20px;
      background:rgba(255,255,255,0.8);
      border-radius:16px;
      padding:18px;
      box-shadow:0 4px 10px rgba(0,0,0,0.1);
      line-height:1.6;
      font-size:1.05rem;
      animation:fadeInUp 2s ease forwards;
      opacity:0;
      max-height:65vh;
      overflow-y:auto;
    }

    button{
      margin-top:25px;
      padding:10px 24px;
      font-size:1.1rem;
      background:#ffb5a7;
      color:#fff;
      border:none;
      border-radius:30px;
      cursor:pointer;
      transition:all 0.3s;
      animation:fadeIn 2.5s ease forwards;
      opacity:0;
    }
    button:hover{background:#e5989b;}

    @keyframes fadeInUp {
      from{opacity:0;transform:translateY(40px);}
      to{opacity:1;transform:translateY(0);}
    }
    @keyframes fadeInDown {
      from{opacity:0;transform:translateY(-30px);}
      to{opacity:1;transform:translateY(0);}
    }
    @keyframes fadeIn {
      from{opacity:0;}
      to{opacity:1;}
    }

    /* 气泡背景 */
    .bubble{
      position:absolute;
      bottom:-100px;
      background:rgba(255,255,255,0.5);
      border-radius:50%;
      animation:floatUp 10s infinite ease-in;
    }
    @keyframes floatUp {
      0%{transform:translateY(0) scale(0.5);opacity:0.7;}
      50%{opacity:1;}
      100%{transform:translateY(-120vh) scale(1);opacity:0;}
    }

    /* 烟花动画 */
    .firework{
      position:absolute;
      width:4px;
      height:4px;
      background:gold;
      border-radius:50%;
      animation:explode 1s ease-out forwards;
    }
    @keyframes explode{
      from{transform:scale(0);}
      to{transform:scale(1.5);opacity:0;}
    }

  </style>
</head>
<body>

  <div class="container">
    <h1>🎂生日快乐 WXY！🎉</h1>
    <div class="text" id="text">
      即使你在班里很调皮，我依然觉得你是一个正义感十足的男孩，希望以后的你也越来越好。<br><br>
      常欢愉，皆胜意，且顺遂。<br>
      如花似叶，岁岁年年，共占春风。<br>
      一岁一礼，一寸欢喜。<br>
      朱颜长似，头上花枝，岁岁年年。<br>
      岁岁春无事，相逢总玉颜。<br>
      愿得长如此，年年物候新。<br>
      且以喜乐，且以永日。<br>
      愿从今后八千年，长似今年。<br>
      山色既无尽，公寿亦如山。<br>
      且舞且歌行且拜，愿君长寿等南山。<br>
      年年约，常相见。但无事，身强健。<br>
      一愿世清平，二愿身强健。三愿临老头，数与君相见。<br>
      但愿颐斋寿金石，岁岁年年作生日。<br>
      从今把定春风笑，且作人间长寿仙。<br>
      万户春风为子寿，坐看沧海起扬尘。<br>
      余生事事无心绪，直向清凉度岁年。<br>
      遥叩芳辰，生辰吉乐。<br>
      日月相望，光明盛昌。<br>
      愿君千万岁，无岁不逢春。<br>
    </div>
    <button id="btn">🌸 点我有惊喜 🌸</button>
  </div>

  <audio id="bgm" loop src="https://cdn.jsdelivr.net/gh/YOUR_AUDIO_LINK/MONET_GARDEN.mp3"></audio>
  <!-- ↑ 请在这里替换成你自己的音乐文件URL，《莫奈花园》合法MP3地址即可 -->

  <script>
    const bubbles = 25;
    for(let i=0;i<bubbles;i++){
      const b=document.createElement('div');
      const size=Math.random()*50+10;
      b.className='bubble';
      b.style.width=size+'px';
      b.style.height=size+'px';
      b.style.left=Math.random()*window.innerWidth+'px';
      b.style.animationDuration=(6+Math.random()*6)+'s';
      b.style.background=`rgba(${200+Math.random()*55},${180+Math.random()*50},${200+Math.random()*55},0.4)`;
      document.body.appendChild(b);
      setInterval(()=>{
        b.style.left=Math.random()*window.innerWidth+'px';
      },12000);
    }

    const btn=document.getElementById('btn');
    const bgm=document.getElementById('bgm');

    // 点击按钮播放音乐 + 烟花效果
    btn.addEventListener('click',()=>{
      bgm.play().catch(()=>{});
      for(let i=0;i<30;i++){
        const f=document.createElement('div');
        f.className='firework';
        f.style.left=(window.innerWidth/2 + (Math.random()*200-100))+'px';
        f.style.top=(window.innerHeight/2 + (Math.random()*200-100))+'px';
        f.style.background=`hsl(${Math.random()*360},100%,60%)`;
        document.body.appendChild(f);
        setTimeout(()=>f.remove(),1000);
      }
      btn.innerText='✨ 愿你天天开心 ✨';
      btn.style.background='#84a59d';
      btn.disabled=true;
    });

    // 首次点击页面播放音乐（防止微信自动播放限制）
    document.body.addEventListener('click',function firstPlay(){
      bgm.play().catch(()=>{});
      document.body.removeEventListener('click',firstPlay);
    });
  </script>

</body>
</html>
