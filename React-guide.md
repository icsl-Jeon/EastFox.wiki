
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
import axios, { AxiosError } from "axios";

export enum Status {
  Idle,
  Pending,
  Succeeded,
  Failed,
}

export interface LoginStatus {
  status: Status;
  userInfo: { name: string; access_token: string };
  errorMessage: string;
}

interface LoginActionPayload {
  email: string;
  name: string;
  access: string;
}

export const fetchUserByLogin = createAsyncThunk<
  LoginActionPayload,
  object,
  { rejectValue: string }
>("fetchUserByLogin", async (loginInfo, thunkAPI) => {
  try {
    const { data } = await axios.post(
      "http://127.0.0.1:8000/user/login",
      loginInfo
    );
    return data;
  } catch (e) {
    return thunkAPI.rejectWithValue("Login failed");
  }
});

// TODO(@): consider localStorage
const initialLogin: LoginStatus = {
  status: Status.Idle,
  userInfo: { name: "", access_token: "" },
  errorMessage: "",
};
const loginSlice = createSlice({
  name: "login",
  initialState: initialLogin,
  reducers: {},
  extraReducers: (builder) => {
    builder.addCase(fetchUserByLogin.fulfilled, (state, action) => {
      state.status = Status.Succeeded;
      state.userInfo.name = action.payload.name;
      state.userInfo.access_token = action.payload.access;
    });
    builder.addCase(fetchUserByLogin.pending, (state) => {
      state.status = Status.Pending;
    });
    builder.addCase(fetchUserByLogin.rejected, (state, action) => {
      console.log(action.payload);
      state.status = Status.Failed;
      if (action.payload) {
        state.errorMessage = action.payload;
      } else {
        state.errorMessage = "Unknown error";
      }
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
  from_date: Date;
  to_date: Date;
  name: String;
  segmentList: Array<Segment>;
  id: number;
}

export interface Strategy {
  strategistList: Array<Strategist>;
}

const initialStrategy: Strategy = {
  strategistList: [],
};

export const fetchStrategy = createAsyncThunk<
  Array<{
    from_date: Date;
    to_date: Date;
    name: String;
  }>,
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
      "http://127.0.0.1:8000/api/strategist/get_strategist_list",
      config
    );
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
      state.strategistList = action.payload.map((item, index) => ({
        from_date: item.from_date,
        to_date: item.to_date,
        name: item.name,
        segmentList: [],
        id: index,
      }));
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

