<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Category Item Manager</title>
  <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
  
</head>
<body>
  <h2>Category Item</h2>
  <div class="form-box">
    Item Name
    <input type="text" id="itemName" placeholder="Enter name">

    Amount:
    <input type="number" id="itemAmount" placeholder="Enter amount">

    <div class="categories">
      <label><input type="radio" name="category" value="food"> Food</label>
      <label><input type="radio" name="category" value="electronics"> Electronics</label>
      <label><input type="radio" name="category" value="skincare"> Skincare</label>
    </div>

    <button onclick="addItem()">Add Item</button>
  </div>

  <div class="category">
    <h3>Food</h3>
    <ul id="foodList"></ul>
  </div>

  <div class="category">
    <h3>Electronics</h3>
    <ul id="electronicsList"></ul>
  </div>

  <div class="category">
    <h3>Skincare</h3>
    <ul id="skincareList"></ul>
  </div>

  <script>
    const API = "https://crudcrud.com/api/a07eece8490d45beb281fb3e910c7fb6/items";

    window.onload = async () => {
      try {
        const res = await axios.get(API);
        res.data.forEach(item => displayItem(item));
      } catch (err) {
        console.error("Error fetching data:", err);
      }
    };

    async function addItem() {
      const name = document.getElementById("itemName").value;
      const amount = document.getElementById("itemAmount").value;
      const category = document.querySelector('input[name="category"]:checked');

      if (!name || !amount || !category) {
        alert("Please enter name, amount, and select a category");
        return;
      }

      const newItem = { name, amount, category: category.value };

      try {
        const res = await axios.post(API, newItem);
        displayItem(res.data);
      } catch (err) {
        console.error("Error adding item:", err);
      }

      document.getElementById("itemName").value = "";
      document.getElementById("itemAmount").value = "";
      category.checked = false;
    }

    function displayItem(item) {
      const listId = item.category + "List";
      const list = document.getElementById(listId);

      const li = document.createElement("li");
      li.innerHTML = `<div>${item.name} - ₹${item.amount}</div>`;

      const delBtn = document.createElement("button");
      delBtn.textContent = "Delete";
      delBtn.onclick = async () => {
        try {
          await axios.delete(`${API}/${item._id}`);
          li.remove();
        } catch (err) {
          console.error("Error deleting item:", err);
        }
      };

      li.appendChild(delBtn);
      list.appendChild(li);
    }
  </script>
</body>
</html>
