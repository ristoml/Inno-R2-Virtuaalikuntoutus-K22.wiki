# User Interface

The goal was to build a responsive app that would be usable by mobile devices. CSS flexbox was utilized to make the UI meet these demands.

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
Home page alternates between two views using conditional rendering. By default it displays Canvas and ControlPanel components.

![UIComponents](https://user-images.githubusercontent.com/98756983/166668468-5d164ec4-94e2-43bd-ae78-72ee1e6409f1.png)

Popup component is displayed on top of Canvas after the user has stopped recording. If the recording is successful and the user enters a name, the view will change to the DataPanel component. Users can also access the DataPanel view by pressing the Load button.

![DataPanel](https://user-images.githubusercontent.com/98756983/166818202-b7346611-b24b-451d-80b9-6f458d4644b4.png)

DataPanel component is made of ResultPanel, Stats and DataTable components. ResultPanel allows users to search previous recordings for viewing, editing or deleting. Stats component displays a line chart built with Recharts. It draws a graph of the knee angle during each squat that was performed. DataTable component displays selected information about the squats and allows users to export all the data to CSV format.

### Info
Info page can be accessed by pressing the Help button from the default Home page view. The page displays information about how to use the app effectively.

# Data and API

Following diagram represents the capture of the motion data and how it is passed along the various components. It also includes the information of how and where the application interacts with the API.

![image](https://user-images.githubusercontent.com/48945145/166679994-9e984e83-7a80-4cbf-8956-fecadaa3bb95.png)




