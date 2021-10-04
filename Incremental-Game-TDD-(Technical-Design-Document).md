## Content Version History <br>
<table border="1">
 <tr>
  <th>Time</th>
  <th>Version</th>
  <th>Author</th>
  <th>Changes</th>
 </tr>
 <tr>
  <td>09-09-2021</td>
  <td>0.0</td>
  <td>Andreas Setiawan</td>
  <td>Initial Document</td>
 </tr>
 <tr>
  <td>30-09-2021</td>
  <td>0.1</td>
  <td>Andreas Setiawan</td>
  <td>Penambahan fitur save/load user progress (local)</td>
 </tr>
 <tr>
  <td>1-10-2021</td>
  <td>0.2</td>
  <td>Andreas Setiawan</td>
  <td>Penambahan fitur cloud save dan analytics menggunakan Firebase</td>
 </tr>
</table>

## Table of Content
<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#content-version-history-">Content Version History</a><br>
<a href="https://github.com/Andre17190177/Game-Programming-Chapter-8/wiki/Incremental-Game-TDD-(Technical-Design-Document)#1-introduction">1. Introduction</a><br>
&emsp;<a href="">1.1 Purpose & Objective</a><br>
&emsp;<a href="">1.2 Project Scope</a><br>
<a href="">2. Technical Overview</a><br>
&emsp;<a href="">2.1 Target System Requirements</a><br>
&emsp;<a href="">2.2 Tools Used</a><br>
&emsp;<a href="">2.3 Engines & Middleware</a><br>
&emsp;<a href="">2.4 File Format</a><br>
&emsp;<a href="">2.5 Technical Code</a><br>
<a href="">3. Technical Feature</a><br>
&emsp;<a href="">3.1 Feature A</a><br>
&emsp;<a href="">3.2 Feature B</a><br>
<a href="">4. Technical Design</a><br>
&emsp;<a href="">4.1 Class Diagram</a><br>
&emsp;<a href="">4.2 Activity Diagram</a><br>
<a href="">5. Administrative Data</a><br>
&emsp;<a href="">5.1 Google Firebase</a><br>
&emsp;<a href="">5.2 Other</a><br>
<a href="">6. Reusable Code</a><br>

## 1. Introduction
&emsp;&emsp;&emsp;Incremental Game adalah clicker game dimana player mengklik koin yang terdapat dalam gameplay untuk mendapatkan gold yang dapat digunakan untuk<br> &emsp;&ensp;mengupgrade resources yang ada. Jumlah gold yang didapat meningkat sesuai dengan jenis resource yang diupgrade. Game ini menggunakan script time yang<br> &emsp;&ensp;membuat gold bertambah setiap detiknya. Progress permainan secara otomatis tersimpan dalam penyimpanan lokal maupun cloud dan player bisa memilih untuk load<br> &emsp;&ensp;progress dari penyimpanan lokal maupun cloud.