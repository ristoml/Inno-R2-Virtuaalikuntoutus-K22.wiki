# User Interface

## Pages
The app is made of two pages, home and info, and makes use of react router. Router makes it possible for the user to navigate between pages by using their paths in the browser address bar.

```JSX
import { BrowserRouter as Router, Route, Routes } from 'react-router-dom'
import Home from './pages/Home'
import Info from './pages/Info'

const App = () => {  
  return (
    <Router>
      <div className='container'>
        <Routes>
          <Route exact path='/' element={<Home />} />
          <Route exact path='/info' element={<Info />} />
        </Routes>
      </div>
    </Router>
  )
}

export default App
```

### Home
Home page alternates between two views using conditional rendering. By default it displays Canvas and ControlPanel -components.

![UIComponents](https://user-images.githubusercontent.com/98756983/166668468-5d164ec4-94e2-43bd-ae78-72ee1e6409f1.png)

![DataPanel](https://user-images.githubusercontent.com/98756983/166818202-b7346611-b24b-451d-80b9-6f458d4644b4.png)

### Info
Info page is used to display information for the user about how to use the app effectively.

# Data and API

Following diagram represents the capture of the motion data and how it is passed along the various components. It also includes the information of how and where the application interacts with the API.

![image](https://user-images.githubusercontent.com/48945145/166679994-9e984e83-7a80-4cbf-8956-fecadaa3bb95.png)




