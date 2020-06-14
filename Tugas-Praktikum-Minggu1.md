1. form input biodata mahasiswa
a. biodata.php
<html>
<body>
<?php
	echo "<right>";
	echo "<table border>";
	echo "<tr>";
	echo "<td>NIM</td>";
	echo "<td>".$_POST['NIM']."</td>";
	echo "</tr>";
	echo "<tr>";
	echo "<td>NAMA</td>";
	echo "<td>".$_POST['Nama']."</td>";
	echo "</tr>";
	echo "<tr>";
	echo "<td>Jenis Kelamin</td>";
	echo "<td>".$_POST['KELAMIN']."</td>";
	echo "</tr>";
	echo "<tr>";
	echo "<td>Program Studi</td>";
	echo "<td>".$_POST['PRODI']."</td>";
	echo "</tr>";
	echo "</table>";
	echo "</right>";
?>
</body>
</html>

![biodata](https://user-images.githubusercontent.com/61130829/84591669-8935eb00-ae6a-11ea-9cf9-a3d238e05d18.PNG)

b. biodata.html
<html>
<body>
<FORM ACTION ="biodata.php" method="POST">
NIM : <INPUT TYPE=TEXT NAME="NIM"> <BR> <BR>
Nama : <INPUT TYPE=TEXT NAME="Nama"> <BR> <BR>
Jenis Kelamin : <BR>
	<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="Laki-laki"> Laki-laki <BR>
	<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="Perempuan"> Perempuan <BR>
Program Studi :
	<SELECT NAME="PRODI" >
	<OPTION VALUE="FISIKA">FISIKA
	<OPTION VALUE="BIOLOGI">BIOLOGI
	<OPTION VALUE="MATEMATIKA">MATEMATIKA
	<OPTION VALUE="SISTEM INFORMASI">SISTEM INFORMASI
	</SELECT>
	<INPUT TYPE=SUBMIT VALUE="Kirim!"><BR>
</FORM>
</body>
</html>

![biodatahtml](https://user-images.githubusercontent.com/61130829/84591678-93f08000-ae6a-11ea-9c35-886eada1d3b1.PNG)

![hasil_latihan1](https://user-images.githubusercontent.com/61130829/84591682-a1a60580-ae6a-11ea-9f6d-ea90ba21b68f.PNG)


2. form input dalam file html
a. formmhs.html
<html>
<body>
<FORM ACTION ="mhs.php" method="POST">
	NIM : <INPUT TYPE=TEXT NAME="NIM"> <BR> <BR>
	Nama : <INPUT TYPE=TEXT NAME="NAMA"> <BR> <BR>
	Jenis Kelamin : <BR>
		<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="Laki-laki"> Laki-laki <BR>
		<INPUT TYPE=RADIO NAME="KELAMIN" VALUE="Perempuan"> Perempuan <BR>
	Alamat : <BR>
		<TEXTAREA NAME="ALAMAT" ROWS=2 COLS=50> </TEXTAREA> <BR>
	Program Studi :
		<SELECT NAME="PRODI" >
		<OPTION VALUE="FISIKA">FISIKA
		<OPTION VALUE="BIOLOGI">BIOLOGI
		<OPTION VALUE="MATEMATIKA">MATEMATIKA
		<OPTION VALUE="SISTEM INFORMASI">SISTEM INFORMASI
		</SELECT>
	<BR>
	Bahasa Pemrograman yang dikuasai : <BR>
		<INPUT TYPE=CHECKBOX NAME="PEMROGRAMAN" VALUE="PASCAL/DELPHI"> PASCAL/DELPHI <BR>
		<INPUT TYPE=CHECKBOX NAME="PEMROGRAMAN" VALUE="C/C++"> C/C++ <BR>
		<INPUT TYPE=CHECKBOX NAME="PEMROGRAMAN" VALUE="Visual Basic"> Visual Basic <BR>
		<INPUT TYPE=SUBMIT VALUE="Kirim!"><BR>
</FORM>
</body>
</html>
![formmhs](https://user-images.githubusercontent.com/61130829/84591693-acf93100-ae6a-11ea-9c11-4237945ada69.PNG)

b. mhs.php
<html>
<body>
<?php
echo "<right>";
echo "<table border>";
echo "<tr>";
echo "<td>NIM</td>";
echo "<td>".$_POST['NIM']."</td>";
echo "</tr>";
echo "<tr>";
echo "<td>NAMA</td>";
echo "<td>".$_POST['NAMA']."</td>";
echo "</tr>";
echo "<tr>";
echo "<td>Jenis Kelamin</td>";
echo "<td>".$_POST['KELAMIN']."</td>";
echo "</tr>";
echo "<tr>";
echo "<td>Alamat</td>";
echo "<td>".$_POST['ALAMAT']."</td>";
echo "</tr>";
echo "<tr>";
echo "<td>Program Studi</td>";
echo "<td>".$_POST['PRODI']."</td>";
echo "</tr>";
echo "<tr>";
echo "<td>Bahasa Pemrograman yang dikuasai</td>";
echo "<td>".$_POST['PEMROGRAMAN']."</td>";
echo "</tr>";
echo "</table>";
echo "</right>";
?>
</body>
</html>

![mhsphp](https://user-images.githubusercontent.com/61130829/84591696-b4b8d580-ae6a-11ea-95a3-cf469968601f.PNG)

![hasil_latihan2](https://user-images.githubusercontent.com/61130829/84591706-bc787a00-ae6a-11ea-8265-ef579f43825f.PNG)