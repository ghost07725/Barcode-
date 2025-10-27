# Barcode-
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>باركود المواقع</title>
    <script src="https://cdn.jsdelivr.net/npm/jsbarcode@3.11.5/dist/JsBarcode.all.min.js"></script>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            padding: 20px;
        }
        .barcode-container {
            margin: 30px;
            padding: 20px;
            border: 1px solid #ddd;
            display: inline-block;
        }
        h3 {
            color: #333;
        }
    </style>
</head>
<body>
    <h1>باركود المواقع الإلكترونية</h1>
    
    <div class="barcode-container">
        <h3>الموقع الأول</h3>
        <svg id="barcode1"></svg>
        <p>https://www.موقعك-الأول.com</p>
    </div>
    
    <div class="barcode-container">
        <h3>الموقع الثاني</h3>
        <svg id="barcode2"></svg>
        <p>https://www.موقعك-الثاني.com</p>
    </div>

    <script>
        // استبدل هذه العناوين بعناوين مواقعك الحقيقية
        JsBarcode("#barcode1", "https://www.موقعك-الأول.com");
        JsBarcode("#barcode2", "https://www.موقعك-الثاني.com");
    </script>
</body>
</html>
