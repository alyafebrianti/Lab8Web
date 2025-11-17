# Lab8Web
# Data Mahasiswa
## Nama : Alya Febrianti
## NIM : 312410692
## Kelas : TI.24.A1
## Mata Kuliah : Pemrograman Web 1

# Membuat Data Base Di Xampp
# Membuat Table 

```
CREATE TABLE data_barang ( id_barang int(10) auto_increment Primary Key, kategori varchar(30), nama varchar(30), gambar varchar(100), harga_beli decimal(10,0), harga_jual decimal(10,0), stok int(4) );
```

# Menambah Data 
```
CREATE TABLE data_barang ( id_barang int(10) auto_increment Primary Key, kategori varchar(30), nama varchar(30), gambar varchar(100), harga_beli decimal(10,0), harga_jual decimal(10,0), stok int(4) );
```

# Membuat LocalHOst 
# koneksi.php 
php
<?php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "latihan1";

$conn = mysqli_connect($host, $user, $pass, $db);

if (!$conn) {
    echo "Koneksi ke server gagal.";
    die();
} 
// Hapus tanda // di bawah ini untuk tes
echo "Koneksi berhasil"; 
?>

<img width="2880" height="1800" alt="Screenshot 2025-11-17 105022" src="https://github.com/user-attachments/assets/54199f62-42a4-435e-8b53-409521f38bb2" />

# index.php

```php
<?php
// Tampilkan error
error_reporting(E_ALL);
ini_set('display_errors', 1);

include("koneksi.php");

// Cek koneksi
if (!$conn) {
    die("Koneksi gagal: " . mysqli_connect_error());
}

// Query data
$sql = "SELECT * FROM data_barang";
$result = mysqli_query($conn, $sql);
?>
```
# Input HTML

```html
<!DOCTYPE html>
<html>
<head>
    <title>Data Barang</title>
    <style>
        body { font-family: Arial; margin: 20px; background: #f4f4f4; }
        .container { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); max-width: 1000px; margin: auto; }
        h1 { text-align: center; color: #333; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #ccc; padding: 10px; text-align: left; }
        th { background: #007BFF; color: white; }
        img { width: 60px; height: 60px; object-fit: cover; border-radius: 5px; }
        a { color: #007BFF; text-decoration: none; }
        a:hover { text-decoration: underline; }
        .btn-tambah { display: inline-block; background: #28a745; color: white; padding: 10px 15px; border-radius: 5px; margin-bottom: 20px; }
    </style>
</head>
<body>
<div class="container">
    <h1>Data Barang</h1>
    <a href="tambah.php" class="btn-tambah">+ Tambah Barang</a>

    <table>
        <tr>
            <th>Gambar</th>
            <th>Nama Barang</th>
            <th>Kategori</th>
            <th>Harga Beli</th>
            <th>Harga Jual</th>
            <th>Stok</th>
            <th>Aksi</th>
        </tr>

        <?php if ($result && mysqli_num_rows($result) > 0): ?>
            <?php while($row = mysqli_fetch_array($result)): ?>
            <tr>
                <td>
                    <?php if ($row['gambar'] && file_exists('gambar/' . $row['gambar'])): ?>
                        <img src="gambar/<?= $row['gambar']; ?>" alt="<?= $row['nama']; ?>">
                    <?php else: ?>
                        [Gambar tidak ada]
                    <?php endif; ?>
                </td>
                <td><?= $row['nama']; ?></td>
                <td><?= $row['kategori']; ?></td>
                <td>Rp <?= number_format($row['harga_beli']); ?></td>
                <td>Rp <?= number_format($row['harga_jual']); ?></td>
                <td><?= $row['stok']; ?></td>
                <td>
                    <a href="ubah.php?id=<?= $row['id_barang']; ?>">Ubah</a> |
                    <a href="hapus.php?id=<?= $row['id_barang']; ?>" 
                       onclick="return confirm('Yakin hapus?')">Hapus</a>
                </td>
            </tr>
            <?php endwhile; ?>
        <?php else: ?>
            <tr>
                <td colspan="7" style="text-align:center; color: red;">
                    Belum ada data! <a href="tambah.php">Tambah sekarang</a>
                </td>
            </tr>
        <?php endif; ?>
    </table>
</div>
</body>
</html>

```
# Output Koneksi Berhasil
<img width="2880" height="1800" alt="Screenshot 2025-11-17 105745" src="https://github.com/user-attachments/assets/8181a62c-0877-4ec5-834a-6e45f4141a61" />

# tambah.php
```php
<?php
error_reporting(E_ALL);
ini_set('display_errors', 1);
include_once 'koneksi.php';

if (isset($_POST['submit'])) {
    $nama = $_POST['nama'];
    $kategori = $_POST['kategori'];
    $harga_jual = $_POST['harga_jual'];
    $harga_beli = $_POST['harga_beli'];
    $stok = $_POST['stok'];
    $gambar = null;

    if ($_FILES['file_gambar']['error'] == 0) {
        $filename = str_replace(' ', '_', $_FILES['file_gambar']['name']);
        $destination = dirname(__FILE__) . '/gambar/' . $filename;
        if (move_uploaded_file($_FILES['file_gambar']['tmp_name'], $destination)) {
            $gambar = $filename;
        }
    }

    $sql = "INSERT INTO data_barang (nama, kategori, harga_jual, harga_beli, stok, gambar) 
            VALUES ('$nama', '$kategori', '$harga_jual', '$harga_beli', '$stok', '$gambar')";
    mysqli_query($conn, $sql);
    header('location: index.php');
}
?>
```

# Input HTML
```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Tambah Barang</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f9f9f9;
            margin: 0;
            padding: 20px;
        }
        h1 {
            font-size: 24px;
            color: #333;
            text-align: center;
            margin-bottom: 30px;
        }
        table {
            width: 100%;
            max-width: 600px;
            margin: auto;
            background: white;
            padding: 20px;
            border: 1px solid #ddd;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        td {
            padding: 8px 0;
            vertical-align: top;
        }
        td:first-child {
            width: 150px;
            font-weight: bold;
            color: #555;
        }
        input[type="text"],
        input[type="number"],
        select,
        input[type="file"] {
            width: 100%;
            padding: 8px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 14px;
        }
        input[type="submit"] {
            background: #0066cc;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            font-size: 14px;
            cursor: pointer;
            margin-top: 15px;
        }
        input[type="submit"]:hover {
            background: #0055aa;
        }
        .kembali {
            display: inline-block;
            margin-top: 10px;
            color: #0066cc;
            text-decoration: none;
            font-size: 14px;
        }
        .kembali:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>

<h1>Tambah Barang</h1>

<table>
<form method="post" action="tambah.php" enctype="multipart/form-data">
    <tr>
        <td>Nama Barang</td>
        <td><input type="text" name="nama" required></td>
    </tr>
    <tr>
        <td>Kategori</td>
        <td>
            <select name="kategori" required>
                <option value="Elektronik">Elektronik</option>
                <option value="Komputer">Komputer</option>
                <option value="Hand Phone">Hand Phone</option>
            </select>
        </td>
    </tr>
    <tr>
        <td>Harga Jual</td>
        <td><input type="number" name="harga_jual" required></td>
    </tr>
    <tr>
        <td>Harga Beli</td>
        <td><input type="number" name="harga_beli" required></td>
    </tr>
    <tr>
        <td>Stok</td>
        <td><input type="number" name="stok" required></td>
    </tr>
    <tr>
        <td>File Gambar</td>
        <td><input type="file" name="file_gambar"></td>
    </tr>
    <tr>
        <td></td>
        <td>
            <input type="submit" name="submit" value="Simpan">
            <a href="index.php" class="kembali">Kembali</a>
        </td>
    </tr>
</form>
</table>

</body>
</html>
```
# Output Tambah Barang
<img width="2880" height="1800" alt="Screenshot 2025-11-17 110529" src="https://github.com/user-attachments/assets/4b06b5ae-5134-455d-8840-0ce96993947f" />

# ubah.php
```php
<?php
error_reporting(E_ALL);
ini_set('display_errors', 1);
include_once 'koneksi.php';

if (isset($_POST['submit'])) {
    $id = $_POST['id'];
    $nama = $_POST['nama'];
    $kategori = $_POST['kategori'];
    $harga_jual = $_POST['harga_jual'];
    $harga_beli = $_POST['harga_beli'];
    $stok = $_POST['stok'];
    $gambar_lama = $_POST['gambar_lama'];
    $gambar = $gambar_lama;

    if ($_FILES['file_gambar']['error'] == 0) {
        $filename = str_replace(' ', '_', $_FILES['file_gambar']['name']);
        $destination = dirname(__FILE__) . '/gambar/' . $filename;
        if (move_uploaded_file($_FILES['file_gambar']['tmp_name'], $destination)) {
            $gambar = $filename;
            if ($gambar_lama && file_exists('gambar/' . $gambar_lama)) {
                unlink('gambar/' . $gambar_lama);
            }
        }
    }

    $sql = "UPDATE data_barang SET 
            nama='$nama', kategori='$kategori', harga_jual='$harga_jual', 
            harga_beli='$harga_beli', stok='$stok', gambar='$gambar' 
            WHERE id_barang='$id'";
    mysqli_query($conn, $sql);
    header('location: index.php');
}

$id = $_GET['id'];
$sql = "SELECT * FROM data_barang WHERE id_barang='$id'";
$result = mysqli_query($conn, $sql);
$data = mysqli_fetch_array($result);
?>
```

# Input HTML
```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Ubah Barang</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f9f9f9;
            margin: 0;
            padding: 20px;
        }
        h1 {
            font-size: 24px;
            color: #333;
            text-align: center;
            margin-bottom: 30px;
        }
        table {
            width: 100%;
            max-width: 600px;
            margin: auto;
            background: white;
            padding: 20px;
            border: 1px solid #ddd;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        td {
            padding: 8px 0;
            vertical-align: top;
        }
        td:first-child {
            width: 150px;
            font-weight: bold;
            color: #555;
        }
        input[type="text"],
        input[type="number"],
        select,
        input[type="file"] {
            width: 100%;
            padding: 8px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 14px;
        }
        input[type="submit"] {
            background: #0066cc;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            font-size: 14px;
            cursor: pointer;
            margin-top: 15px;
        }
        input[type="submit"]:hover {
            background: #0055aa;
        }
        .kembali {
            display: inline-block;
            margin-top: 10px;
            color: #0066cc;
            text-decoration: none;
            font-size: 14px;
        }
        .kembali:hover {
            text-decoration: underline;
        }
        .gambar-lama {
            margin-top: 5px;
        }
        .gambar-lama img {
            width: 80px;
            height: 80px;
            object-fit: cover;
            border-radius: 4px;
            border: 1px solid #ddd;
        }
    </style>
</head>
<body>

<h1>Ubah Barang</h1>

<table>
<form method="post" action="ubah.php" enctype="multipart/form-data">
    <input type="hidden" name="id" value="<?= $data['id_barang']; ?>">
    <input type="hidden" name="gambar_lama" value="<?= $data['gambar']; ?>">
    
    <tr>
        <td>Nama Barang</td>
        <td><input type="text" name="nama" value="<?= $data['nama']; ?>" required></td>
    </tr>
    <tr>
        <td>Kategori</td>
        <td>
            <select name="kategori" required>
                <option value="Elektronik" <?= $data['kategori'] == 'Elektronik' ? 'selected' : ''; ?>>Elektronik</option>
                <option value="Komputer" <?= $data['kategori'] == 'Komputer' ? 'selected' : ''; ?>>Komputer</option>
                <option value="Hand Phone" <?= $data['kategori'] == 'Hand Phone' ? 'selected' : ''; ?>>Hand Phone</option>
            </select>
        </td>
    </tr>
    <tr>
        <td>Harga Jual</td>
        <td><input type="number" name="harga_jual" value="<?= $data['harga_jual']; ?>" required></td>
    </tr>
    <tr>
        <td>Harga Beli</td>
        <td><input type="number" name="harga_beli" value="<?= $data['harga_beli']; ?>" required></td>
    </tr>
    <tr>
        <td>Stok</td>
        <td><input type="number" name="stok" value="<?= $data['stok']; ?>" required></td>
    </tr>
    <tr>
        <td>File Gambar</td>
        <td>
            <input type="file" name="file_gambar">
            <?php if ($data['gambar']): ?>
                <div class="gambar-lama">
                    <p>Gambar saat ini:</p>
                    <img src="gambar/<?= $data['gambar']; ?>" alt="Gambar lama">
                </div>
            <?php endif; ?>
        </td>
    </tr>
    <tr>
        <td></td>
        <td>
            <input type="submit" name="submit" value="Simpan Perubahan">
            <a href="index.php" class="kembali">Kembali</a>
        </td>
    </tr>
</form>
</table>
</body>
</html>
```
# Output Ubah
<img width="2880" height="1800" alt="Screenshot 2025-11-17 111113" src="https://github.com/user-attachments/assets/44116c81-75bf-464e-b96b-160463e88d6e" />

# hapus.php

```php
<?php
include_once 'koneksi.php';

if (isset($_GET['id'])) {
    $id = $_GET['id'];
    $sql = "SELECT * FROM data_barang WHERE id_barang='$id'";
    $result = mysqli_query($conn, $sql);
    $data = mysqli_fetch_array($result);

    if (isset($_POST['confirm'])) {
        $sql = "DELETE FROM data_barang WHERE id_barang='$id'";
        mysqli_query($conn, $sql);
        if ($data['gambar'] && file_exists('gambar/' . $data['gambar'])) {
            unlink('gambar/' . $data['gambar']);
        }
        header('location: index.php');
    }
} else {
    header('location: index.php');
}
?>
```

# Input HTML
```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Hapus Barang</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f9f9f9;
            margin: 0;
            padding: 20px;
        }
        h1 {
            font-size: 24px;
 bekannt: #333;
            text-align: center;
            margin-bottom: 30px;
        }
        .container {
            width: 100%;
            max-width: 600px;
            margin: auto;
            background: white;
            padding: 20px;
            border: 1px solid #ddd;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            text-align: center;
        }
        .info {
            margin: 20px 0;
            padding: 15px;
            background: #fff3cd;
            border: 1px solid #ffeaa7;
            border-radius: 4px;
            color: #856404;
        }
        .btn {
            background: #dc3545;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            font-size: 14px;
            cursor: pointer;
            margin: 0 5px;
        }
        .btn:hover {
            background: #c82333;
        }
        .btn-kembali {
            background: #6c757d;
        }
        .btn-kembali:hover {
            background: #5a6268;
        }
        .gambar {
            margin: 15px 0;
        }
        .gambar img {
            width: 100px;
            height: 100px;
            object-fit: cover;
            border-radius: 4px;
            border: 1px solid #ddd;
        }
    </style>
</head>
<body>

<h1>Hapus Barang</h1>

<div class="container">
    <div class="info">
        <strong>Yakin ingin menghapus barang berikut?</strong>
    </div>

    <p><strong>Nama:</strong> <?= $data['nama']; ?></p>
    <p><strong>Kategori:</strong> <?= $data['kategori']; ?></p>
    <p><strong>Harga Jual:</strong> Rp <?= number_format($data['harga_jual']); ?></p>

    <?php if ($data['gambar']): ?>
        <div class="gambar">
            <img src="gambar/<?= $data['gambar']; ?>" alt="Gambar">
        </div>
    <?php endif; ?>

    <form method="post" style="display:inline;">
        <button type="submit" name="confirm" class="btn">Ya, Hapus</button>
    </form>
    <a href="index.php" class="btn btn-kembali">Tidak, Kembali</a>
</div>

</body>
</html>
```
# Output Hapus Barang
<img width="2880" height="1800" alt="Screenshot 2025-11-17 111104" src="https://github.com/user-attachments/assets/5381754c-f125-448b-85b6-a377c6362c71" />
