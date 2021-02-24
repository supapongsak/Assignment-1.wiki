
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
<li><h3>ติดตั้ง Jenkins ด้วยคำสั่งด้านล่าง</h3>
<pre>brew install jenkins</pre>
</li>
<h1>😍 2. Compile Code ใน Jenkins</h1>
<li><h3>ขั้นตอนแรกเลย Jenkins จะ start ที่ localhost:8080 เป็น default อยู่แล้ว แต่ก่อนหน้านั้นให้พิมพ์คำสั่งด้านล่างเพิ่อสั่งให้ jenkins ทำงาน จากนั้นเข้าไปที่ localhost:8080 จะได้ดังภาพ หาก login เข้ามาใน Dashboard แล้ว (ในที่นี้ขอใช้ภาพที่แคปปัจจุบัน)</h3></li>
<pre>brew services start jenkins-lts</pre>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Jenkins%20Dash%20Board.png"></img>
<li><h3>จากนั้นทดลองสร้างโปรเจคเพื่อ Compile Code ภาษา ฺBash Shell Script โดยการคลิกที่ New Item จากนั้นเลือก Freestyle Project ตั้งชื่อ Project ให้เสร็จแล้วกด Ok จะได้ผลลัพธืดังภาพ ในที่นี้ตั้งชื่อ Project ว่า Supapong Sakulkoo</h3></li>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Screen%20Shot%202564-02-24%20at%2002.36.44.png"></img>
<li><h3>ต่อมาให้ตั้งค่า configuration ใน project โดยให้คลิกที่ Source Code Management Tab แล้วใส่ code ที่เราต้องการลงไป</h3></li>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Screen%20Shot%202564-02-24%20at%2002.39.43.png"></img>
<li><h3>จากนั้นกด Save แล้วคลิก Build จะได้ผลลัพธ์ดังภาพ</h3></li>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Screen%20Shot%202564-02-24%20at%2002.40.05.png"></img>
<li><h3>จากนั้น</h3></li>
<h1>😍 3. การติดตั้ง Robotframework Plugin </h1>
<h3>เบื้องต้นให้ไปที่ Manage Jenkins -> Manage Plugin -> Installed และค้นหาคำว่า Robot Framework Plugin ตรงช่อง Search จะได้ดังภาพแล้วกดติดตั้ง</h3>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Install%20Plugin.png"></img>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Search%20Robot.png"></img>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Install%20Robot%20Framework%20Plugin.png"></img>
<h1>😍 4. การติดตั้งค่า Robotframework Plugin </h1>
<h3>สร้างโปรเจคโดยการไปที่ New Item แล้วเลือก Freestyle Project จากนั้นใส่ชื่อโปรเจคเหมือนเดิม แล้วกด Ok</h3>
</h3>จากนั้น ตั้งค่าต่างๆใน Configuration ของ Project ตามนี้ ตามภาพด้านล่าง</h3>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Screen%20Shot%202564-02-24%20at%2017.13.46.png"></img>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Screen%20Shot%202564-02-24%20at%2017.14.04.png"></img>
<h3>ในกรณีนี้ผมจะใช้ github project ที่เตรียมไว้ มาใช้ในการทดสอบ robotgramework ก็จะต้องตั้งค่าในส่วนของ git เพื่อให้ jenkins ไป clone โปรเจคตรงนี้มาได้ แล้วถึงจะไปทดสอบด้วย robot framework ได้</h3>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Screen%20Shot%202564-02-24%20at%2017.13.33.png"></img>
<h3>เมื่อตั้งค่าเสร็จทุกอย่างแล้วก็กด Apply -> Save -> Build เลย</h3>
<h1>การตั้งค่า Jenkins ให้ Pull Github ได้</h1>
<h3>ขั้นแรกเราจะต้องไปติดตั้ง Plugin ของ Github ที่ชืิื่อว่า Github Pull Request Plugin ก่อน แล้วทำการติดตั้ง เหมือนตอนติดตั้ง Robot Framework Plugin</h3>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Git1.png"><img>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Git2.png"><img>
<h3>จากนั้นทำการสร้างโปรเจคเหมือนเดิมโดยไปที่ New Item -> Freestyle Project ตั้งชื่อให้มันแล้วกด ok</h3>
<h3>จากนั้นทำการตั้งค่า Configuration ของ Project ดังภาพ</h3>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Pull%20Git%20.png"></img>
<img src="https://github.com/supapongsak/Assignment-1/blob/main/image_jenkins/Pull%20Git%202.png"></img>
<h3>Note : Repository URL คือ Remote Repository ที่ Jenkins จะไปทำการดึง Pull มา</h3>