Welcome to the MI-amor wiki!
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cita Especial</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f9;
            text-align: center;
            margin: 0;
            padding: 0;
        }
        
        .content {
            margin-top: 50px;
        }
        
        img {
            width: 300px;
            border-radius: 10px;
        }
        
        button {
            background-color: #ff5c8d;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
            margin: 10px;
        }
        
        button:hover {
            background-color: #f75c8e;
        }
    </style>
</head>

<body>
    <div class="content">
        <img src="https://i.pinimg.com/736x/d4/f1/b2/d4f1b256aa038abfd7e1392a1f4dd99c.jpg" alt="Taylor Swift">
        <h1>¡Hola, corazón! ¿Cómo estás?</h1>
        <p>Te invito este 14 de febrero a una cita conmigo, tú y Taylor Swift.</p>
        <button onclick="aceptarCita()">si corazon</button>
        <button onclick="rechazarCita()">OBVIO Q SI</button>
    </div>

    <script>
        function aceptarCita() {
            window.location.href = "https://i.pinimg.com/736x/22/97/8b/22978b9022560d3754472ebdd03fc0bd.jpg"; // Redirigir a una imagen o página al aceptar
        }

        function rechazarCita() {
            window.location.href = "https://i.pinimg.com/736x/c6/51/bc/c651bca203ffd06c17e99f307487194f.jpg"; // Redirigir a una imagen o página al rechazar
        }
    </script>
</body>

</html>