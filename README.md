# vs-code-ext-express-api-gen-routes 🚀

AI-powered route management extension for Visual Studio Code.

Quickly create Express sub-routes and automatically fix missing route code directly from the VS Code Title Bar and Explorer context menu.

---

# 🎯 Main Features

## ➕ addSubRoute

Automatically creates and registers sub-route structures for Express applications.

The extension generates:

* Route files
* Router configuration
* Route registration
* Modular API structure

### Example

```js id="c3m7e0"
router.use("/users", usersRouter);
```

---

## 🛠️ fix

The **fix** command automatically detects and regenerates missing or incomplete route code inside selected files.

### Example Problems Fixed

Missing export:

```js id="ecf7r1"
export { router };
```

Missing router initialization:

```js id="w7lfc2"
const router = express.Router();
```

Missing imports:

```js id="m1f8d9"
import express from "express";
```

The extension automatically regenerates required code sections and fixes structure issues.

---

# 📁 Folder Structure

```bash id="n6y4qp"
vs-code-ext-boilerplate
│
├── .vscode
├── Config
├── Public
├── node_modules
├── .env
├── .env.local
├── app.js
├── config.json
├── configLoader.js
├── package-lock.json
├── package.json
├── port.js
├── routes.js
└── server.js
```

---

# 🛠️ Commands

| Command       | Description                                |
| ------------- | ------------------------------------------ |
| `addSubRoute` | Creates modular Express sub-routes         |
| `fix`         | Detects and regenerates missing route code |

---

# 🚀 Why Use This Extension?

* Save backend development time
* Quickly repair broken route files
* Maintain clean Express architecture
* Improve productivity inside VS Code
* Avoid repetitive manual fixes

---

# 🧠 Built With

* Node.js (https://nodejs.org)
* Express.js (https://expressjs.com)
* VS Code Extension API (https://code.visualstudio.com/)
* JavaScript
* HTML5

---

# 📄 License

MIT License

---

# Support

* ⭐ Star the Repository

  ```md
  (https://github.com/keshavsoft/vs-code-ext-express-api-gen-routes)
  ```

* 🍴 Fork the Repository

  ```md
  (https://github.com/your-username/vs-code-ext-express-api-gen-routes/fork)
  ```

* 🚀 Share with Developers

  ```md
  (https://marketplace.visualstudio.com/items?itemName=KeshavSoft.vs-code-ext-express-api-gen-routes)
  ```

* 🛒 VS Code Marketplace Extension

  ```md
  (https://marketplace.visualstudio.com/items?itemName=KeshavSoft.vs-code-ext-express-api-gen-routes)
  ```
