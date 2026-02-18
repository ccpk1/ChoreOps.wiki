### 💡 **Tips & Tricks: Automatically Apply a Penalty for Overdue Chore**  

Want to enforce responsibility when a chore isn't completed on time? **Set up an automation** to apply a penalty whenever a chore becomes **Overdue**.  

🔹 **How It Works:**  
- Create an **automation** triggered when a specific chore's state changes to **Overdue**.  
- Call the **`apply_penalty` service** and specify the **penalty name** (must be pre-defined in KidsChores settings).  

📌 **Example Setup:**  
![image](https%3A//github.com/user-attachments/assets/b89931de-51d3-494e-88e0-c35ebcf5b23f)
![image](https%3A//github.com/user-attachments/assets/82a7c4bb-0d89-4656-973b-90427959c5ff)

🛠 **Step 1:** Create an **automation** triggered by a chore reaching the "Overdue" state.  
⚙️ **Step 2:** Add an action to call the **`kidschores.apply_penalty`** service.  
📝 **Step 3:** Specify the **penalty name** (must match a penalty already set in your configuration).  

💡 **Why This is Useful?**  
✅ Encourages kids to complete chores on time.  
✅ Fully automated—no need to manually apply penalties.  
✅ Works seamlessly with existing chore tracking in Home Assistant.  
