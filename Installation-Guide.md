<h1> Installation Guide </h1>


<h2> Prerequisites </h2>

You have to install the following:

* [Node js](https://nodejs.org/en/download/) for the backend side
* [Angular](https://angular.io/) for the frontend side
* [MongoDB](https://www.mongodb.com/) for database

<h2> Installation Steps </h2>

**1. Git clone the repository**

```
git clone https://github.com/eellak/gsoc2019-tms.git
```

**2. Install the node-js dependencies**

```
npm install --save

```

**3. Configure the mongodb**

In the [app.js](https://github.com/eellak/gsoc2019-tms/blob/master/backend/app.js) configure your mongodb credentials.

**4. Start node-js server**

```
cd backend
npm start
```

**5. Install angular dependencies**

```
cd frontend
npm install --save
```

**6. Start angular app**

```
cd frontend
ng serve
```