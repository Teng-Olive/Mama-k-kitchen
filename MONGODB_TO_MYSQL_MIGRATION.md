# MongoDB to MySQL Migration Guide

## Steps to Complete the Migration

### 1. **Create a Database in XAMPP**

1. Start XAMPP Control Panel
2. Click **Start** next to Apache and MySQL
3. Open `http://localhost/phpmyadmin` in your browser
4. Click on "New" to create a new database
5. Name it `ecommerce` (or update your .env file with a different name)
6. Click "Create"

### 2. **Update your .env file**

Add the following environment variables to your backend `.env` file:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=ecommerce
DB_PORT=3306
```

**Note:** By default, XAMPP MySQL has:
- Username: `root`
- Password: (empty)
- Host: `localhost`
- Port: `3306`

### 3. **Install Dependencies** (Already done)

The following packages have been installed:
- `sequelize` - ORM for MySQL
- `mysql2` - MySQL driver for Node.js

Your package.json has been updated automatically.

### 4. **Files Created/Updated**

**New Configuration File:**
- [backend/config/database.js](backend/config/database.js) - Sequelize configuration

**New Models:**
- [backend/models/User.js](backend/models/User.js) - User model (replaces userModels.js)
- [backend/models/Product.js](backend/models/Product.js) - Product model (replaces productModels.js)
- [backend/models/OrderModel.js](backend/models/OrderModel.js) - Order model (replaces orderModels.js)

**Updated Controllers:**
- [backend/controllers/userControllers.js](backend/controllers/userControllers.js) - Updated to use Sequelize
- [backend/controllers/productControllers.js](backend/controllers/productControllers.js) - Updated to use Sequelize
- [backend/controllers/cartControllers.js](backend/controllers/cartControllers.js) - Updated to use Sequelize
- [backend/controllers/orderControllers.js](backend/controllers/orderControllers.js) - Updated to use Sequelize

**Updated Server:**
- [backend/server.js](backend/server.js) - Updated to import new database config

### 5. **Key Changes from MongoDB to MySQL**

| Feature | MongoDB | MySQL (Sequelize) |
|---------|---------|-------------------|
| ID Type | ObjectId (_id) | UUID (id) |
| Query | findOne(), findById() | findOne({where:...}), findByPk() |
| Create | new Model() + save() | Model.create() |
| Update | findByIdAndUpdate() | update({...}, {where:...}) |
| Delete | findByIdAndDelete() | destroy({where:...}) |
| Find All | find({}) | findAll() |

### 6. **Start Your Server**

Run your backend server:

```bash
npm run server
```

You should see messages like:
```
MySQL database connection established successfully
Database synchronized
Server started on Port: 4000
```

### 7. **Important Notes**

- The `sequelize.sync({ alter: false })` command creates tables automatically if they don't exist
- Change `alter: false` to `alter: true` if you want Sequelize to automatically update table structures (be careful with this in production)
- All old MongoDB models can be deleted once everything is working
- The migration preserves all your business logic - only the database queries changed

### 8. **Troubleshooting**

**Error: "connect ECONNREFUSED 127.0.0.1:3306"**
- Make sure MySQL is running in XAMPP Control Panel
- Check DB_HOST and DB_PORT in your .env file

**Error: "ER_BAD_DB_ERROR"**
- Make sure you created the database in phpmyadmin
- Check DB_NAME in your .env file

**Error: "ER_ACCESS_DENIED_FOR_USER"**
- Check DB_USER and DB_PASSWORD in your .env file
- Default for XAMPP is `root` with empty password

### 9. **Next Steps**

Once the backend is working:
1. Test your API endpoints
2. The frontend code doesn't need changes (it communicates via API)
3. Admin panel code doesn't need changes either

Enjoy your free local database setup! 🎉
