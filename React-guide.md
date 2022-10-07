
### Intialize typescript 
```
cd <project_repo>
npx create-react-app frontend --template typescript
```

### Top level

```tsx
import React from "react";
import "./App.css";
import { BrowserRouter as Router, Route, Routes } from "react-router-dom";
import CanvasPage from "./pages/CanvasPage";
import LandingPage from "./pages/LandingPage";
import { Provider } from "react-redux";
import store from "./store/store";

function App() {
  return (
    <Provider store={store}>
      <div className="App">
        <Router>
          <Routes>
            <Route path={"/"} element={<LandingPage />} />
            <Route path={"/canvas"} element={<CanvasPage />} />
          </Routes>
        </Router>
      </div>
    </Provider>
  );
}

export default App;

```

```css
@import url("https://maxcdn.bootstrapcdn.com/bootstrap/latest/css/bootstrap.min.css");
```

### store

#### store.ts

```ts
import { configureStore, combineReducers } from "@reduxjs/toolkit";
import loginSlice from "./user";
import strategySlice from "./strategy";

const rootReducer = combineReducers({
  login: loginSlice.reducer,
  strategy: strategySlice.reducer,
});

const store = configureStore({
  reducer: rootReducer,
});

export type AppDispatch = typeof store.dispatch;
export type AppState = ReturnType<typeof rootReducer>;
export default store;


```

#### user.ts

```tsx
import { createSlice, createAsyncThunk, PayloadAction } from "@reduxjs/toolkit";
import axios from "axios";

export interface LoginStatus {
  status: "idle" | "pending" | "succeeded" | "failed";
  userInfo: { name: string };
  errorMessage: string;
}

export const fetchUserByLogin = createAsyncThunk(
  "fetchUserByLogin",
  async (loginInfo: { username: string; password: string }, thunkAPI) => {
    const config = {
      headers: {
        "Content-type": "application/json",
      },
    };
    const { data } = await axios.post(
      "http://127.0.0.1:8000/user/login/",
      { username: loginInfo.username, password: loginInfo.password },
      config
    );
    return data;
  }
);

// TODO(@): consider localStorage
const initialLogin: LoginStatus = {
  status: "idle",
  userInfo: { name: "" },
  errorMessage: "",
};
const loginSlice = createSlice({
  name: "login",
  initialState: initialLogin,
  reducers: {},
  extraReducers: (builder) => {
    builder.addCase(fetchUserByLogin.fulfilled, (state, action) => {
      state.status = "succeeded";
      state.userInfo.name = action.payload.username;
    });
    builder.addCase(fetchUserByLogin.pending, (state, action) => {
      state.status = "pending";
    });
    builder.addCase(fetchUserByLogin.rejected, (state, action) => {
      // TODO: action typing?
    });
  },
});

export default loginSlice;

```

#### strategy.ts
```tsx
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";
import axios from "axios";

export interface Segment {
  dateStart: Date;
  dateEnd: Date;
}

export interface Strategist {
  segmentList: Array<Segment>;
}

export interface Strategy {
  strategistList: Array<Strategist>;
}

const initialStrategy: Strategy = {
  strategistList: [],
};

export const fetchStrategy = createAsyncThunk<
  [],
  string,
  { rejectValue: string }
>("fetchStrategy", async (accessToken, thunkAPI) => {
  try {
    const config = {
      headers: {
        Authorization: `Bearer ${accessToken}`,
      },
    };
    const { data } = await axios.get(
      "http://127.0.0.1:8000//api/strategist/get_strategist_list",
      config
    );
    console.log(data);
    return data;
  } catch (e) {
    return thunkAPI.rejectWithValue("Fetch strategy failed");
  }
});

const strategySlice = createSlice({
  name: "strategy",
  initialState: initialStrategy,
  reducers: {},
  extraReducers: (builder) => {
    builder.addCase(fetchStrategy.fulfilled, (state, action) => {
      state.strategistList = action.payload;
    });
    builder.addCase(fetchStrategy.rejected, (state, action) => {
      state.strategistList = [];
    });
  },
});

export default strategySlice;

```

### Components

#### Canvas.tsx

```tsx
import React, { useEffect } from "react";
import { useSelector } from "react-redux";
import { AppState } from "../store/store";
import { useDispatch } from "react-redux";
import { AppDispatch } from "../store/store";
import { fetchStrategy } from "../store/strategy";

export default function Canvas() {
  const loginStatus = useSelector((state: AppState) => state.login);
  const dispatch: AppDispatch = useDispatch();

  useEffect(() => {
    if (loginStatus.status === "succeeded") {
      console.log("Will load strategy here.");
      dispatch(fetchStrategy(loginStatus.userInfo.access_token));
    }
  }, [loginStatus]);

  return loginStatus.status === "succeeded" ? (
    <div>Keep working! </div>
  ) : (
    <div>Please login first.</div>
  );
}

```

#### Login.tsx

```tsx
import React, { useEffect } from "react";
import { useSelector } from "react-redux";
import { AppState } from "../store/store";
import { useDispatch } from "react-redux";
import { AppDispatch } from "../store/store";
import Button from "react-bootstrap/Button";
import loginSlice, { fetchUserByLogin } from "../store/user";

const loginInput = { username: "jbs", password: "jbs4235v" };

export default function Login() {
  const loginStatus = useSelector((state: AppState) => state.login);
  const dispatch: AppDispatch = useDispatch();
  const handleClick = (event: React.MouseEvent) => {
    event.preventDefault();
    const response = dispatch(fetchUserByLogin(loginInput));
    console.log(response);
  };

  return <Button onClick={handleClick}>Login</Button>;
}

```


### pages

#### CanvasPages.tsx

```tsx
import Canvas from "../components/Canvas";
import Login from "../components/Login";

export default function CanvasPage() {
  return (
    <div>
      <h2>Welcome to canvas page!</h2>
      <Login />
      <Canvas />
    </div>
  );
}
```

