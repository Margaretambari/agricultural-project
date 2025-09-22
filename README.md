# agricultural-project
Agricultural crops

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Agriculture Dashboard</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f4f4f4;
    }
    header {
      background: #28a745;
      color: white;
      padding: 1em;
      text-align: center;
    }
    .container {
      max-width: 1000px;
      margin: 20px auto;
      padding: 20px;
      background: white;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    h2 {
      color: #28a745;
    }
    form {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    input, select, button {
      padding: 10px;
      font-size: 16px;
    }
    button {
      background: #28a745;
      color: white;
      border: none;
      cursor: pointer;
    }
    button:hover {
      background: #218838;
    }
    .crop-list {
      margin-top: 20px;
    }
    .crop {
      background: #f9f9f9;
      padding: 10px;
      margin-bottom: 10px;
      border-left: 5px solid #28a745;
    }
  </style>
</head>
<body>
  <header>
    <h1>Agriculture Dashboard</h1>
  </header>
  <div class="container">
    <h2>Add New Crop</h2>
    <form id="cropForm">
      <input type="text" id="cropName" placeholder="Crop Name" required>
      <input type="text" id="cropType" placeholder="Crop Type (e.g., Rice, Wheat)" required>
      <input type="number" id="cropArea" placeholder="Area (hectares)" required>
      <button type="submit">Add Crop</button>
    </form>
    <div class="crop-list" id="cropList">
      <!-- Crop items will appear here -->
    </div>
  </div>

  <script>
    const form = document.getElementById('cropForm');
    const cropList = document.getElementById('cropList');

    form.addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('cropName').value;
      const type = document.getElementById('cropType').value;
      const area = document.getElementById('cropArea').value;

      if (!name || !type || !area) return;

      const cropDiv = document.createElement('div');
      cropDiv.className = 'crop';
      cropDiv.innerHTML = `
        <strong>${name}</strong> - ${type} | Area: ${area} ha
        <button onclick="removeCrop(this)">Remove</button>
      `;
      cropList.appendChild(cropDiv);

      form.reset();
    });

    function removeCrop(button) {
      const cropDiv = button.parentElement;
      cropDiv.remove();
    }
  </script>
</body>
</html>
