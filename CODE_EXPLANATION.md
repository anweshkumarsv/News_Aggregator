# News Aggregator - Complete Code Explanation

A full-stack blogging platform that allows users to register, create, edit, and manage news articles with category-based filtering. The application features user authentication, post management, and real-time data synchronization between frontend and backend.

---

## Table of Contents

1. [Project Architecture](#project-architecture)
2. [Backend Structure](#backend-structure)
3. [Frontend Structure](#frontend-structure)
4. [Data Flow](#data-flow)
5. [Setup Instructions](#setup-instructions)
6. [API Endpoints](#api-endpoints)

---

## Project Architecture

```
News_Aggregator/
├── backend/                 # Express.js REST API
│   ├── index.js            # Main server entry point
│   ├── model/              # MongoDB schemas
│   │   ├── user.js
│   │   ├── post.js
│   │   └── category.js
│   ├── routes/             # API route handlers
│   │   ├── auth.js         # Register & Login
│   │   ├── user.js         # User management
│   │   ├── posts.js        # Post CRUD operations
│   │   └── categories.js   # Category management
│   ├── images/             # Uploaded files storage
│   ├── package.json
│   └── .env                # Environment variables
│
└── frontend/               # React SPA
    └── src/
        ├── App.js          # Main router configuration
        ├── index.js        # React entry point
        ├── context/        # Global state management
        │   ├── Context.js
        │   └── Reducer.js
        ├── pages/          # Page components
        │   ├── home/
        │   ├── login/
        │   ├── details/
        │   └── account/
        ├── components/     # Reusable components
        │   ├── header/
        │   ├── footer/
        │   ├── blog/
        │   ├── category/
        │   └── create/
        ├── assets/         # Images, icons, data
        └── index.css       # Global styles
```

---

## Backend Structure

### 1. **Backend Entry Point** (`backend/index.js`)

```javascript
const express = require("express")
const app = express()
const dotenv = require("dotenv")
const mongoose = require("mongoose")
const multer = require("multer")
const path = require("path")

// Load environment variables
dotenv.config()

// Middleware
app.use(express.json())
app.use("/images", express.static(path.join(__dirname, "/images")))

// MongoDB Connection
mongoose
  .connect(process.env.CONNECTION_URL, {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  })
  .then(console.log("Connected to MongoDB"))
  .catch((err) => console.log(err))

// File Upload Configuration (Multer)
const storage = multer.diskStorage({
  destination: (req, file, callb) => {
    callb(null, "images")
  },
  filename: (req, file, callb) => {
    callb(null, req.body.name)
  },
})
const upload = multer({ storage: storage })

// Upload endpoint
app.post("/upload", upload.single("file"), (req, res) => {
  res.status(200).json("File has been uploaded")
})

// Routes
app.use("/auth", require("./routes/auth"))
app.use("/users", require("./routes/user"))
app.use("/posts", require("./routes/posts"))
app.use("/category", require("./routes/categories"))

// Start Server
app.listen("5000", () => {
  console.log("Backend running on port 5000...")
})
```

**Key Points:**
- **Express Server**: Runs on port 5000
- **MongoDB**: Connected via `CONNECTION_URL` env variable
- **Multer**: Handles file uploads to `/images` directory
- **Static Files**: Serves images at `/images` endpoint
- **Routes**: Four main API route modules

---

### 2. **Database Models**

#### **User Model** (`backend/model/user.js`)

```javascript
const mongoose = require("mongoose")

const UserSchema = new mongoose.Schema(
  {
    username: {
      type: String,
      require: true,
      unique: true,
    },
    email: {
      type: String,
      require: true,
      unique: true,
    },
    password: {
      type: String,
      require: true,
    },
    profilePic: {
      type: String,
      default: "",
    },
  },
  { timestamps: true }
)

module.exports = mongoose.model("User", UserSchema)
```

**Fields:**
- `username`: Unique identifier for user login
- `email`: Contact information
- `password`: Encrypted with bcrypt (10 salt rounds)
- `profilePic`: Profile image filename
- `timestamps`: Auto-generated `createdAt` and `updatedAt`

---

#### **Post Model** (`backend/model/post.js`)

```javascript
const mongoose = require("mongoose")

const PostSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      require: true,
      unique: true,
    },
    desc: {
      type: String,
      require: true,
    },
    photo: {
      type: String,
      require: false,
    },
    username: {
      type: String,
      require: true,
    },
    categories: {
      type: Array,
      require: false,
    },
  },
  { timestamps: true }
)

module.exports = mongoose.model("Post", PostSchema)
```

**Fields:**
- `title`: Post heading (unique)
- `desc`: Post content/description
- `photo`: Filename of uploaded image
- `username`: Author reference
- `categories`: Array of category tags
- `timestamps`: Creation and update dates

---

#### **Category Model** (`backend/model/category.js`)

```javascript
const mongoose = require("mongoose")

const CategorySchema = new mongoose.Schema({
  name: {
    type: String,
    require: true,
  },
})

module.exports = mongoose.model("Category", CategorySchema)
```

**Fields:**
- `name`: Category name (e.g., "Technology", "Sports")

---

### 3. **Authentication Routes** (`backend/routes/auth.js`)

```javascript
const router = require("express").Router()
const User = require("../model/User")
const bcrypt = require("bcrypt")

// Register endpoint
router.post("/register", async (req, res) => {
  try {
    // Hash password
    const salt = await bcrypt.genSalt(10)
    const hashedPass = await bcrypt.hash(req.body.password, salt)

    // Create new user
    const newUser = new User({
      username: req.body.username,
      email: req.body.email,
      password: hashedPass,
    })

    const user = await newUser.save()
    res.status(200).json(user)
  } catch (error) {
    res.status(500).json(error)
  }
})

// Login endpoint
router.post("/login", async (req, res) => {
  try {
    // Find user by username
    const user = await User.findOne({ username: req.body.username })
    !user && res.status(400).json("Wrong Credentials!")

    // Compare password
    const validate = await bcrypt.compare(req.body.password, user.password)
    !validate && res.status(400).json("Wrong Credentials!")

    // Return user data without password
    const { password, ...other } = user._doc
    res.status(200).json(other)
  } catch (error) {
    res.status(500).json(error)
  }
})

module.exports = router
```

**Features:**
- **Register**: Creates new user with hashed password
- **Login**: Validates credentials and returns user data
- **Password Security**: Uses bcrypt with 10 salt rounds
- **Error Handling**: Returns appropriate status codes

---

### 4. **User Routes** (`backend/routes/user.js`)

```javascript
const router = require("express").Router()
const User = require("../model/User")
const Post = require("../model/Post")
const bcrypt = require("bcrypt")

// Update user
router.put("/:id", async (req, res) => {
  if (req.body.userId === req.params.id) {
    // Hash password if updating
    if (req.body.password) {
      const salt = await bcrypt.genSalt(10)
      req.body.password = await bcrypt.hash(req.body.password, salt)
    }
    try {
      const updatedUser = await User.findByIdAndUpdate(
        req.params.id,
        { $set: req.body },
        { new: true }
      )
      res.status(200).json(updatedUser)
    } catch (error) {
      res.status(500).json(error)
    }
  } else {
    res.status(401).json("You can update only your account")
  }
})

// Delete user (cascading delete)
router.delete("/:id", async (req, res) => {
  if (req.body.userId === req.params.id) {
    try {
      const user = await User.findById(req.params.id)
      // Delete all posts by this user
      await Post.deleteMany({ username: user.username })
      // Delete user account
      await User.findByIdAndDelete(req.params.id)
      res.status(200).json("User has been deleted...")
    } catch (error) {
      res.status(500).json(error)
    }
  } else {
    res.status(401).json("You can delete only your account")
  }
})

// Get user by ID
router.get("/:id", async (req, res) => {
  try {
    const user = await User.findById(req.params.id)
    const { password, ...other } = user._doc
    res.status(200).json(other)
  } catch (error) {
    res.status(400).json(error)
  }
})

module.exports = router
```

**Features:**
- **Update**: Modify user info with password re-hashing
- **Delete**: Removes user and all associated posts (cascading)
- **Get**: Retrieves user profile without password
- **Security**: Validates user ID before modifying

---

### 5. **Post Routes** (`backend/routes/posts.js`)

```javascript
const router = require("express").Router()
const Post = require("../model/Post")

// Create post
router.post("/", async (req, res) => {
  const newPost = new Post(req.body)
  try {
    const savePost = await newPost.save()
    res.status(200).json(savePost)
  } catch (error) {
    res.status(500).json(error)
  }
})

// Update post
router.put("/:id", async (req, res) => {
  try {
    const post = await Post.findById(req.params.id)
    // Only author can update
    if (post.username === req.body.username) {
      const updatePost = await Post.findByIdAndUpdate(
        req.params.id,
        { $set: req.body },
        { new: true }
      )
      res.status(200).json(updatePost)
    } else {
      res.status(401).json("You can update only your post!")
    }
  } catch (error) {
    res.status(500).json(error)
  }
})

// Delete post
router.delete("/:id", async (req, res) => {
  try {
    const post = await Post.findById(req.params.id)
    // Only author can delete
    if (post.username === req.body.username) {
      await post.delete()
      res.status(200).json("Post has been deleted!")
    } else {
      res.status(401).json("You can delete only your post!")
    }
  } catch (error) {
    res.status(500).json(error)
  }
})

// Get single post
router.get("/:id", async (req, res) => {
  try {
    const post = await Post.findById(req.params.id)
    res.status(200).json(post)
  } catch (error) {
    res.status(404).json(error)
  }
})

// Get all posts (with filters)
router.get("/", async (req, res) => {
  const username = req.query.user
  const catName = req.query.cat
  try {
    let posts
    // Filter by username
    if (username) {
      posts = await Post.find({ username: username })
    }
    // Filter by category
    else if (catName) {
      posts = await Post.find({
        categories: { $in: [catName] }
      })
    }
    // Get all posts
    else {
      posts = await Post.find()
    }
    res.status(200).json(posts)
  } catch (error) {
    res.status(404).json(error)
  }
})

module.exports = router
```

**Features:**
- **Create**: Save new post with author info
- **Update**: Modify post (author only)
- **Delete**: Remove post (author only)
- **Get Single**: Retrieve post by ID
- **Get All**: Fetch posts with optional filters (user/category)

---

### 6. **Category Routes** (`backend/routes/categories.js`)

```javascript
const router = require("express").Router()
const Category = require("../model/Category")

// Create category
router.post("/", async (req, res) => {
  const newCat = new Category(req.body)
  try {
    const savedCat = await newCat.save()
    res.status(200).json(savedCat)
  } catch (error) {
    res.status(500).json(error)
  }
})

// Get all categories
router.get("/", async (req, res) => {
  try {
    const cat = await Category.find()
    res.status(200).json(cat)
  } catch (error) {
    res.status(500).json(error)
  }
})

module.exports = router
```

**Features:**
- **Create**: Add new category
- **Get All**: Retrieve all categories

---

## Frontend Structure

### 1. **Main App Component** (`frontend/src/App.js`)

```javascript
import React, { useContext } from "react"
import { BrowserRouter as Router, Switch, Route } from "react-router-dom"
import { Footer } from "./components/footer/Footer"
import { Header } from "./components/header/Header"
import { Home } from "./pages/home/Home"
import { Login } from "./pages/login/Login"
import { Regsiter } from "./pages/login/Regsiter"
import { DetailsPages } from "./pages/details/DetailsPages"
import { Account } from "./pages/account/Account"
import { Create } from "./components/create/Create"
import { Context } from "./context/Context"

const App = () => {
  const { user } = useContext(Context)
  return (
    <Router>
      <Header />
      <Switch>
        <Route exact path='/' component={Home} />
        <Route exact path='/login' component={Login} />
        <Route exact path='/register' component={Regsiter} />
        <Route exact path='/post/:id' component={DetailsPages} />
        <Route exact path='/account' component={Account} />
        <Route exact path='/create' component={Create} />
      </Switch>
      <Footer />
    </Router>
  )
}

export default App
```

**Routes:**
- `/` - Home page (all posts)
- `/login` - Login page
- `/register` - Registration page
- `/post/:id` - Single post details
- `/account` - User profile & settings
- `/create` - Create new post

---

### 2. **Global State Management**

#### **Context** (`frontend/src/context/Context.js`)

```javascript
import { createContext, useEffect, useReducer } from "react"
import Reducer from "./Reducer"

const initState = {
  user: JSON.parse(localStorage.getItem("user")) || null,
  FetchData: false,
  error: false,
}

export const Context = createContext(initState)

export const ContextProvider = ({ children }) => {
  const [state, dispatch] = useReducer(Reducer, initState)

  // Persist user to localStorage
  useEffect(() => {
    localStorage.setItem("user", JSON.stringify(state.user))
  }, [state.user])

  return (
    <Context.Provider
      value={{
        user: state.user,
        FetchData: state.FetchData,
        error: state.error,
        dispatch,
      }}
    >
      {children}
    </Context.Provider>
  )
}
```

**Features:**
- **Initial State**: Loads user from localStorage if exists
- **Reducer Pattern**: Manages auth and loading states
- **Persistence**: Saves user to localStorage on change
- **Context API**: Provides global state to all components

---

#### **Reducer** (`frontend/src/context/Reducer.js`)

```javascript
const Reducer = (state, action) => {
  switch (action.type) {
    case "LOGINSTART":
      return { user: null, FetchData: true, error: false }
    case "LOGINSUCC":
      return { user: action.payload, FetchData: false, error: false }
    case "LOGINFAILED":
      return { user: null, FetchData: false, error: true }
    case "LOGOUT":
      return { user: null, FetchData: false, error: false }
    case "UPDATE_START":
      return { ...state, FetchData: true }
    case "UPDATE_SUCC":
      return { user: action.payload, FetchData: false, error: false }
    case "UPDATE_FAILED":
      return { user: state.user, FetchData: false, error: true }
    default:
      return state
  }
}
export default Reducer
```

**Actions:**
- `LOGINSTART`: Initiates login (loading)
- `LOGINSUCC`: Login successful (stores user)
- `LOGINFAILED`: Login failed (sets error)
- `LOGOUT`: Clears user session
- `UPDATE_START/SUCC/FAILED`: User profile updates

---

### 3. **Pages**

#### **Home Page** (`frontend/src/pages/home/Home.jsx`)

```javascript
import React, { useEffect, useState } from "react"
import { Card } from "../../components/blog/Card"
import { Category } from "../../components/category/Category"
import axios from "axios"
import { useLocation } from "react-router-dom"

export const Home = () => {
  const [posts, setPosts] = useState([])
  const { search } = useLocation()

  useEffect(() => {
    const fetchPost = async () => {
      const res = await axios.get("/posts" + search)
      setPosts(res.data)
    }
    fetchPost()
  }, [search])

  return (
    <>
      <Category />
      <Card posts={posts} />
    </>
  )
}
```

**Flow:**
1. Gets search query from URL (`?user=...` or `?cat=...`)
2. Fetches filtered posts from backend
3. Renders Category slider + Post cards
4. Re-fetches when filters change

---

#### **Login Page** (`frontend/src/pages/login/Login.jsx`)

```javascript
import React, { useContext, useRef } from "react"
import axios from "axios"
import { Context } from "../../context/Context"

export const Login = () => {
  const userRef = useRef()
  const passRef = useRef()
  const { dispatch, FetchData } = useContext(Context)

  const handleSubmit = async (e) => {
    e.preventDefault()
    dispatch({ type: "LOGINSTART" })
    try {
      const res = await axios.post("/auth/login", {
        username: userRef.current.value,
        password: passRef.current.value,
      })
      dispatch({ type: "LOGINSUCC", payload: res.data })
      window.location.replace("/")
    } catch (error) {
      dispatch({ type: "LOGINFAILED" })
    }
  }

  return (
    <section className='login'>
      <form onSubmit={handleSubmit}>
        <input type='text' ref={userRef} required placeholder='Username' />
        <input type='password' ref={passRef} required placeholder='Password' />
        <button type='submit' disabled={FetchData}>Log in</button>
      </form>
    </section>
  )
}
```

**Flow:**
1. User enters username and password
2. Submits to `/auth/login` endpoint
3. On success: Stores user in context & redirects to home
4. On failure: Shows error state

---

#### **Register Page** (`frontend/src/pages/login/Regsiter.jsx`)

```javascript
import React, { useState } from "react"
import axios from "axios"

export const Regsiter = () => {
  const [username, setUsername] = useState("")
  const [email, setEmail] = useState("")
  const [password, setPassword] = useState("")
  const [error, setError] = useState(false)

  const handleSubmit = async (e) => {
    e.preventDefault()
    setError(false)
    try {
      const res = await axios.post("/auth/register", {
        username,
        email,
        password,
      })
      res.data && window.location.replace("/login")
    } catch (error) {
      setError(true)
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input onChange={(e) => setUsername(e.target.value)} placeholder='Username' />
      <input onChange={(e) => setEmail(e.target.value)} placeholder='Email' />
      <input onChange={(e) => setPassword(e.target.value)} placeholder='Password' />
      <button type='submit'>Register</button>
      {error && <span>Something went wrong</span>}
    </form>
  )
}
```

**Flow:**
1. User fills registration form
2. Submits to `/auth/register`
3. On success: Redirects to login page
4. On failure: Shows error message

---

#### **Post Details Page** (`frontend/src/pages/details/DetailsPages.jsx`)

```javascript
import React, { useContext, useEffect, useState } from "react"
import axios from "axios"
import { Link, useLocation } from "react-router-dom"
import { Context } from "../../context/Context"

export const DetailsPages = () => {
  const { pathname } = useLocation()
  const postId = pathname.split("/")[2]
  
  const [post, setPost] = useState({})
  const [title, setTitle] = useState("")
  const [desc, setDesc] = useState("")
  const [update, setUpdate] = useState(false)
  
  const { user } = useContext(Context)
  const PublicFlo = "http://localhost:5000/images/"

  // Fetch post on mount
  useEffect(() => {
    const getPost = async () => {
      const res = await axios.get("/posts/" + postId)
      setPost(res.data)
      setTitle(res.data.title)
      setDesc(res.data.desc)
    }
    getPost()
  }, [postId])

  // Delete post
  const handleDelete = async () => {
    try {
      await axios.delete(`/posts/${post._id}`, {
        data: { username: user.username }
      })
      window.location.replace("/")
    } catch (error) {}
  }

  // Update post
  const handleUpdate = async () => {
    try {
      await axios.put(`/posts/${post._id}`, {
        username: user.username,
        title,
        desc
      })
      window.location.reload()
    } catch (error) {}
  }

  return (
    <section className='singlePage'>
      {post.photo && <img src={PublicFlo + post.photo} alt='' />}
      
      {post.username === user?.username && (
        <div className='buttons'>
          <button onClick={() => setUpdate(true)}>Edit</button>
          <button onClick={handleDelete}>Delete</button>
          {update && <button onClick={handleUpdate}>Update</button>}
        </div>
      )}

      {update ? (
        <input type='text' value={title} onChange={(e) => setTitle(e.target.value)} />
      ) : (
        <h1>{post.title}</h1>
      )}

      {update ? (
        <textarea value={desc} onChange={(e) => setDesc(e.target.value)} />
      ) : (
        <p>{post.desc}</p>
      )}

      <p>Author: <Link to={`/?user=${post.username}`}>{post.username}</Link></p>
    </section>
  )
}
```

**Features:**
- **View**: Display single post with image and content
- **Edit**: Toggle edit mode for title and description
- **Update**: Save changes (author only)
- **Delete**: Remove post (author only)
- **Author Link**: Click author name to filter by user

---

#### **Account Page** (`frontend/src/pages/account/Account.jsx`)

```javascript
import React, { useContext, useState } from "react"
import axios from "axios"
import { Context } from "../../context/Context"

export const Account = () => {
  const { user, dispatch } = useContext(Context)
  
  const [file, setFile] = useState(null)
  const [username, setUsername] = useState("")
  const [email, setEmail] = useState("")
  const [password, setPassword] = useState("")
  const [succ, setSucc] = useState(false)
  
  const PublicFlo = "http://localhost:5000/images/"

  const handleSubmit = async (e) => {
    e.preventDefault()
    dispatch({ type: "UPDATE_START" })
    
    const updateUser = {
      userId: user._id,
      username,
      email,
      password,
    }

    // Upload profile picture if selected
    if (file) {
      const data = new FormData()
      const filename = Date.now() + file.name
      data.append("name", filename)
      data.append("file", file)
      updateUser.profilePic = filename

      try {
        await axios.post("/upload", data)
      } catch (error) {
        console.log(error)
      }
    }

    // Update user profile
    try {
      const res = await axios.put("/users/" + user._id, updateUser)
      setSucc(true)
      dispatch({ type: "UPDATE_SUCC", payload: res.data })
      window.location.reload()
    } catch (error) {
      dispatch({ type: "UPDATE_FAILED" })
    }
  }

  return (
    <section className='accountInfo'>
      <div className='content'>
        <div className='left'>
          <img src={file ? URL.createObjectURL(file) : PublicFlo + user.profilePic} />
          <input type='file' onChange={(e) => setFile(e.target.files[0])} />
        </div>
        
        <form className='right' onSubmit={handleSubmit}>
          <input placeholder={user.username} onChange={(e) => setUsername(e.target.value)} />
          <input placeholder={user.email} onChange={(e) => setEmail(e.target.value)} />
          <input type='password' onChange={(e) => setPassword(e.target.value)} />
          <button type='submit'>Update</button>
          {succ && <span>Profile Updated!</span>}
        </form>
      </div>
    </section>
  )
}
```

**Features:**
- **Profile Picture**: Upload and preview new profile photo
- **Update Info**: Change username, email, password
- **File Upload**: Sends image to `/upload` endpoint
- **Validation**: Only authenticated users can access

---

### 4. **Components**

#### **Header** (`frontend/src/components/header/Header.jsx`)

```javascript
import React from "react"
import { User } from "./User"
import { nav } from "../../assets/data/data"
import { Link } from "react-router-dom"

export const Header = () => {
  // Add shadow on scroll
  window.addEventListener("scroll", function () {
    const header = this.document.querySelector(".header")
    header.classList.toggle("active", this.window.scrollY > 100)
  })

  return (
    <header className='header'>
      <div className='logo'>
        <img src={logo} alt='logo' width='100px' />
      </div>
      <nav>
        <ul>
          {nav.map((link) => (
            <li key={link.id}>
              <Link to={link.url}>{link.text}</Link>
            </li>
          ))}
        </ul>
      </nav>
      <div className='account'>
        <User />
      </div>
    </header>
  )
}
```

**Features:**
- Navigation links mapped from data file
- User profile component integration
- Scroll-based styling

---

#### **User Profile Menu** (`frontend/src/components/header/User.jsx`)

```javascript
import React, { useContext, useState } from "react"
import { Context } from "../../context/Context"
import { Link } from "react-router-dom"

export const User = () => {
  const { user, dispatch } = useContext(Context)
  const [profileOpen, setProfileOpen] = useState(false)
  const PublicFlo = "http://localhost:5000/images/"

  const handleLogout = () => {
    dispatch({ type: "LOGOUT" })
  }

  return (
    <div className='profile'>
      {user ? (
        <>
          <button className='img' onClick={() => setProfileOpen(!profileOpen)}>
            <img src={PublicFlo + user.profilePic} alt='' />
          </button>
          {profileOpen && (
            <div className='openProfile'>
              <Link to='/account'>
                <img src={PublicFlo + user.profilePic} alt='' />
                <h4>{user.username}</h4>
              </Link>
              <Link to='/create'>
                <h4>Create Post</h4>
              </Link>
              <button onClick={handleLogout}>
                <h4>Log Out</h4>
              </button>
            </div>
          )}
        </>
      ) : (
        <Link to='/login'>
          <button>My Account</button>
        </Link>
      )}
    </div>
  )
}
```

**Features:**
- Shows user profile if logged in
- Dropdown menu with options
- Login button if not authenticated
- Logout functionality

---

#### **Create Post** (`frontend/src/components/create/Create.jsx`)

```javascript
import React, { useState, useContext } from "react"
import axios from "axios"
import { Context } from "../../context/Context"

export const Create = () => {
  const [title, setTitle] = useState("")
  const [desc, setDesc] = useState("")
  const [file, setFile] = useState(null)
  const { user } = useContext(Context)

  const handleSubmit = async (e) => {
    e.preventDefault()

    const newPost = {
      username: user.username,
      title,
      desc,
    }

    // Upload image if selected
    if (file) {
      const data = new FormData()
      const filename = Date.now() + file.name
      data.append("name", filename)
      data.append("file", file)
      newPost.photo = filename

      try {
        await axios.post("/upload", data)
      } catch (error) {
        console.log(error)
      }
    }

    // Create post
    try {
      const res = await axios.post("/posts", newPost)
      window.location.replace("/post/" + res.data._id)
    } catch (error) {}
  }

  return (
    <section className='newPost'>
      {file && <img src={URL.createObjectURL(file)} alt='preview' />}
      <form onSubmit={handleSubmit}>
        <input type='file' onChange={(e) => setFile(e.target.files[0])} />
        <input type='text' placeholder='Title' onChange={(e) => setTitle(e.target.value)} />
        <textarea onChange={(e) => setDesc(e.target.value)}></textarea>
        <button type='submit'>Create Post</button>
      </form>
    </section>
  )
}
```

**Features:**
- File upload with preview
- Title and description input
- Automatic image upload and association
- Redirect to post after creation

---

#### **Category Slider** (`frontend/src/components/category/Category.jsx`)

```javascript
import React, { useEffect, useState } from "react"
import Slider from "react-slick"
import axios from "axios"
import { Link } from "react-router-dom"

export const Category = () => {
  const [cats, setCat] = useState([])
  const { search } = useLocation()

  const sliderSettings = {
    dots: false,
    infinite: true,
    speed: 500,
    slidesToShow: 3,
    slidesToScroll: 2,
  }

  useEffect(() => {
    const getCat = async () => {
      const res = await axios.get("/category" + search)
      setCat(res.data)
    }
    getCat()
  }, [search])

  return (
    <section className='category'>
      <Slider {...sliderSettings}>
        {category.map((item) => (
          <div className='box' key={item.id}>
            <img src={item.cover} alt='cover' />
            <Link to={`/?cat=${item.name}`}>
              <h4>{item.category}</h4>
            </Link>
          </div>
        ))}
      </Slider>
    </section>
  )
}
```

**Features:**
- Carousel display of categories
- Click to filter posts by category
- React Slick for responsive carousel

---

#### **Post Cards** (`frontend/src/components/blog/Card.jsx`)

```javascript
import React from "react"
import { Link } from "react-router-dom"

export const Card = ({ posts }) => {
  const PublicFlo = "http://localhost:5000/images/"

  return (
    <section className='blog'>
      <div className='grid3'>
        {posts.map((item) => (
          <div className='box' key={item.id}>
            {item.photo && <img src={PublicFlo + item.photo} alt='' />}
            <div className='details'>
              <div className='tag'>
                {item.categories?.map((c) => (
                  <a key={c}>#{c}</a>
                ))}
              </div>
              <Link to={`/post/${item._id}`}>
                <h3>{item.title}</h3>
              </Link>
              <p>{item.desc.slice(0, 180)}...</p>
              <div className='date'>
                {new Date(item.createdAt).toDateString()}
              </div>
            </div>
          </div>
        ))}
      </div>
    </section>
  )
}
```

**Features:**
- Grid layout of posts
- Image preview
- Category tags
- Truncated description
- Post creation date

---

## Data Flow

### Authentication Flow

```
User Registration:
┌─────────────────┐
│ Register Form   │
└────────┬────────┘
         │ POST /auth/register
         ▼
┌─────────────────┐
│ Backend: Hash   │
│ Password        │
└────────┬────────┘
         │ Save to DB
         ▼
┌─────────────────┐
│ Redirect to     │
│ Login Page      │
└─────────────────┘

User Login:
┌──────────────────┐
│ Login Form       │
└────────┬─────────┘
         │ POST /auth/login
         ▼
┌──────────────────┐
│ Backend: Verify  │
│ Credentials      │
└────────┬─────────┘
         │ Return User Data
         ▼
┌──────────────────┐
│ Context: Store   │
│ User + LocalStore│
└────────┬─────────┘
         │ Redirect to Home
         ▼
┌──────────────────┐
│ Home Page        │
└──────────────────┘
```

### Post Creation Flow

```
┌──────────────────┐
│ Create Form      │
│ (Title, Desc,    │
│  Image)          │
└────────┬─────────┘
         │
         ├─ POST /upload (image)
         │
         └─ POST /posts (post data)
           ▼
┌──────────────────┐
│ Backend: Save    │
│ to MongoDB       │
└────────┬─────────┘
         │ Return Post ID
         ▼
┌──────────────────┐
│ Redirect to      │
│ Post Details     │
└──────────────────┘
```

### Post Filtering Flow

```
Home Page Load
     │
     ├─ Check URL params (?user=X or ?cat=Y)
     │
     └─ GET /posts?user=X or GET /posts?cat=Y
        │
        ▼
    Backend Query:
    - If user param: Find posts by username
    - If cat param: Find posts with category
    - Else: Return all posts
        │
        ▼
   Display Results in Cards
```

---

## Setup Instructions

### Prerequisites
- Node.js (v14+)
- MongoDB (local or Atlas)
- npm or yarn

### Backend Setup

```bash
cd backend
npm install

# Create .env file
echo "CONNECTION_URL=mongodb+srv://your-user:your-password@cluster.mongodb.net/news-aggregator" > .env

npm start
# Runs on http://localhost:5000
```

**Required Environment Variables:**
- `CONNECTION_URL`: MongoDB connection string

### Frontend Setup

```bash
cd frontend
npm install
npm start
# Runs on http://localhost:3000
```

**Note:** Frontend proxy is configured to `http://localhost:5000/` in `package.json`

---

## API Endpoints

### Authentication (`/auth`)
- `POST /auth/register` - Register new user
- `POST /auth/login` - Login user

### Users (`/users`)
- `GET /users/:id` - Get user profile
- `PUT /users/:id` - Update user profile
- `DELETE /users/:id` - Delete user account

### Posts (`/posts`)
- `GET /posts` - Get all posts
- `GET /posts?user=username` - Get posts by user
- `GET /posts?cat=category` - Get posts by category
- `GET /posts/:id` - Get single post
- `POST /posts` - Create post
- `PUT /posts/:id` - Update post (author only)
- `DELETE /posts/:id` - Delete post (author only)

### Categories (`/category`)
- `GET /category` - Get all categories
- `POST /category` - Create category

### Files (`/upload`)
- `POST /upload` - Upload image file

### Static (`/images`)
- `GET /images/:filename` - Retrieve uploaded image

---

## Key Technologies

### Backend
- **Express.js**: Web framework
- **MongoDB**: NoSQL database
- **Mongoose**: ODM for MongoDB
- **bcrypt**: Password hashing
- **Multer**: File upload handling

### Frontend
- **React**: UI library
- **React Router**: Client-side routing
- **Axios**: HTTP client
- **Context API**: State management
- **React Icons**: Icon library
- **React Slick**: Carousel component

---

## Security Notes

1. **Password Hashing**: All passwords hashed with bcrypt (10 salt rounds)
2. **Authorization**: Posts/users can only be modified by owner
3. **File Storage**: Images stored locally in `/backend/images`
4. **User Persistence**: Session persisted to localStorage

---

## Common Issues & Solutions

**Issue**: "Cannot find module mongoose"
- **Solution**: Run `npm install` in backend folder

**Issue**: MongoDB connection error
- **Solution**: Check `CONNECTION_URL` in `.env` file

**Issue**: Images not loading
- **Solution**: Ensure backend is running and `/images` directory exists

**Issue**: CORS errors
- **Solution**: Frontend proxy already configured in `package.json`

---

This completes the comprehensive code explanation for the News Aggregator project!
