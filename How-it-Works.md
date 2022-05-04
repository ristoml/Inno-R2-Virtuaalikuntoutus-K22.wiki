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

### Info
Info page is used to display information for the user about how to use the app effectively.

# Data
![image](https://user-images.githubusercontent.com/98756983/166674517-b17b7a4b-e464-48ab-bf84-4e5a01f8bc8b.png)




