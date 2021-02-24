
<marquee direction="left" behavior="scroll" scrollamount="10" id="scroll-title">ศุภพงศ์ สกุลคู 593021591-7 Sec 2 </marquee>
<h1>😍 1. ติดตั้ง Jenkins ใน Mac OS</h1>
<ul>
    <li><h3>ติดตั้ง Homebrew ก่อน ในที่นี้เครื่องผมมีแล้ว แต่ถ้าจะติดตั้งสามารถดูวิธีติดตั้งโดยกดปุ่มด้านล่าง</h3>
    <h3 id="homebrew">Homebrew Website : <button style="border-radius:10px;padding:10px 10px;background-color:orange;color:yellow;"><a href="https://brew.sh/index_th">Homebrew</a></button></h3>
    </li>
<li>
        <h3>ทำการติดตั้ง Java sdk 8 หรือ 11 เพราะ Jenkins ใช้ Java version 8 หรือ 11 เท่านั้น โดยใช้คำสั่ง</h3>
        <pre>brew tap caskroom/versions
brew cask install adoptopenjdk/openjdk/adoptopenjdk8</pre>
</li>
    <li><h3> ต่อไปคือขึ้นตอนการ install fastlane ซึ่ง Fastlane คือ Tool ที่จะเข้ามาช่วยทำ Continuous Delivery เพื่อส่ง Build ของเราไปยัง Environment ต่างๆ ที่เราต้องการ ติดตั้งโดยพิมพ์โค้ดด้านล่างลงใน terminal</h3></li>
<pre>brew cask install fastlane</pre>
<li><h3>ติดตั้ง Jenkins ด้วยคำสั่งด้านล่าง หากทำสำเร็จจะได้ดังภาพ</h3>
<pre>brew install jenkins</pre>
