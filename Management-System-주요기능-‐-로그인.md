## 📌설명
checkIsLoggedIn 미들웨어를 통해 유저가 로그인 했는지를 먼저 검사해줍니다.
이후 login.tsx 에서 axios 를 이용해 백엔드에 로그인 정보를 POST 방식으로 요청한후
user.manager.ts 를 통해 DB의 비밀번호와 아이디가 일치한다면 DB에 저장된 ID번호를 jwt 토큰에 담아 반환하고
useNavigate 훅을 이용해 메인 페이지로 이동합니다. jwt 토큰은 5시간 동안 유지되고 유저는 토큰이 만료되면
유저는 자동으로 로그아웃 됩니다.

#### 💻Code

<details>
<summary>checkIsLoggedIn.ts</summary>

```
export function validationIsLogggedIn(
  req: Request | any,
  res: Response,
  next: NextFunction
) {
  const token = req.headers.authorization?.split(" ")[1];
  if (token) {
    try {
      const decoded = jwt.verify(
        token,
        config.get("jwt.passphase")!
      ) as DecodedToken;
      req.userId = decoded.ID;
      return next();
    } catch (err) {
      console.error(err);
    }
  }
  return next("UNAUTHORIZED ACTION");
}
```
</details>
<details>
<summary>login.tsx</summary>

```
import { Button, Checkbox, Form, Input, Card, Row, Col } from "antd";
import { useState, useEffect } from "react";
import axios from "axios";
import { Link, useNavigate } from "react-router-dom";
import { useCookies } from "react-cookie";
import jwt_decode from "jwt-decode";
import { decodedToken } from "./dashboard/dashBoard";

interface LoginForm {
  email: any;
  password: any;
}
function Login() {
  console.log("login page");
  const [form] = Form.useForm<LoginForm>();
  const navigate = useNavigate();
  const onFinish = async ({ email, password, remember }) => {
    try {
      const res = await axios.post("/auth/login", { email, password });
      localStorage.setItem("jwt", res.data.data);
      if (remember) {
        setCookie("rememberEmail", email, { path: "/" });
      } else {
        removeCookie("rememberEmail");
      }
      if (localStorage.getItem("jwt")) {
        const decodedToken: decodedToken = jwt_decode(
          localStorage.getItem("jwt")
        );
        localStorage.setItem("decoded_jwt", JSON.stringify(decodedToken));
        const role: string = decodedToken.Role;
        {
          role === "User" && navigate("/Project");
        }
        {
          role === "Admin" && navigate("/Project");
        }
      }
    } catch (err) {
      if (err.response.status === 400) {
        alert("please enter the correct ID and Password");
      } else {
        alert("Erorr");
      }
    }
  };

  const onFinishFailed = (errorInfo: never) => {
    console.log("Failed:", errorInfo);
  };

  const [email, setEmail] = useState("");

  const [cookies, setCookie, removeCookie] = useCookies(["rememberEmail"]);

  useEffect(() => {
    if (cookies.rememberEmail !== undefined) {
      setEmail(cookies.rememberEmail);
      setTimeout(() => form.resetFields(), 300);
    }
  }, []);

  return (
    <div
      style={{
        width: "100%",
        height: "100%",
        backgroundImage: `url("https://blusignalsystems.com/wp-content/uploads/2016/12/Savin-NY-Website-Background-Web1.jpg")`,
        backgroundSize: "auto",
        backgroundRepeat: "repeat-x",
        backgroundPositionY: "bottom",
      }}
    >
      <div
        style={{
          display: "flex",
          justifyContent: "center",
          alignItems: "center",
          minHeight: "100vh",
          flexWrap: "wrap",
        }}
      >
        <Card
          title={
            <div style={{ fontSize: "35px", margin: "5%" }}>
              Management System
            </div>
          }
          style={{
            width: "500px",
            textAlign: "center",
            border: "2px solid gray",
          }}
        >
          <Form
            form={form}
            name="Login"
            layout="vertical"
            style={{ maxWidth: 600, margin: "15px" }}
            initialValues={{ email: email, remember: true }}
            onFinish={onFinish}
            onFinishFailed={onFinishFailed}
            autoComplete="off"
          >
            <Form.Item
              label={<div style={{ fontSize: "16px" }}>Email</div>}
              name="email"
              rules={[
                { required: true, message: "Please input your username!" },
              ]}
            >
              <Input
                size="large"
                type="email"
                placeholder="email"
                autoComplete={"email"}
                className="inputValue"
              />
            </Form.Item>

            <Form.Item
              label={<div style={{ fontSize: "16px" }}>Password</div>}
              name="password"
              rules={[
                { required: true, message: "Please input your password!" },
              ]}
            >
              <Input.Password
                type="password"
                size="large"
                placeholder="password"
                className="inputValue"
              />
            </Form.Item>
            <Row>
              <Col span={12} style={{ textAlign: "left" }}>
                <Form.Item name="remember" valuePropName="checked">
                  <Checkbox>Remember me</Checkbox>
                </Form.Item>
              </Col>
              <Col span={12} style={{ textAlign: "right" }}>
                <Link
                  to="/forgotpassword"
                  style={{ color: "black", lineHeight: "32px" }}
                >
                  Find ID / PW
                </Link>
              </Col>
            </Row>

            <Form.Item>
              <Button
                htmlType="submit"
                style={{
                  width: "100%",
                  backgroundColor: "black",
                  color: "white",
                }}
              >
                Login
              </Button>
            </Form.Item>

            <Form.Item>
              <Link to="/SignUp">
                <Button
                  style={{
                    width: "100%",
                    backgroundColor: "rgb(45,68,134)",
                    color: "white",
                  }}
                >
                  Sign Up
                </Button>
              </Link>
            </Form.Item>
          </Form>
        </Card>
      </div>
    </div>
  );
}

export default Login;

```
</details>
<details>
<summary>user.manager.ts</summary>

```
import { randomBytes, timingSafeEqual, scryptSync } from "crypto";
import { User } from "../models/usermodel";
import jwt from "jsonwebtoken";
import { pool } from "../db/db";
import config from "config";
import e from "express";
const TAG = "UserManager";
class UserManager {
  async findUserByEmail(email: string): Promise<User | null> {
    try {
      let [users, _] = (await pool.query(
        "SELECT * FROM user WHERE Email = ? limit 0, 1",
        [email]
      )) as [User[], any];
      if (users.length) return users[0];
      else return null;
    } catch (err) {
      console.error(new Date(), TAG, "findUserByEmail", err);
      return null;
    }
  }
  async login(username: string, password: string) {
    const user = await this.findUserByEmail(username);
    if (user) {
      if (user.isActive === "Deactivated") {
        return { success: false, error: "user_is_deactivated" };
      }
      let passwordpass = await this.comparePassword(user.Password, password);
      if (passwordpass) {
        await pool.query("UPDATE user SET LastLoginTime = NOW() WHERE ID =?", [
          user.ID,
        ]);
        return { success: true, data: this.generateAccessToken(user) };
      } else {
        return { success: false, error: "invalid_password" };
      }
    } else {
      return { success: false, error: "user_not_found" };
    }
  }
  async SignUp(
    FirstName: string,
    LastName: string,
    Company: string,
    Password: string,
    PhoneNumber: string,
    Email: string
  ) {
    try {
      const hashedPassword = await this.hashPassword(Password);
      const [emailChecker] = await pool.execute(
        "SELECT ID, Invited FROM user WHERE Email = ?",
        [Email]
      );
      console.log(emailChecker[0]);
      if (emailChecker.length > 0 && emailChecker[0].Invited == 0) {
        return { message: "email already exists", emailChecker };
      }
      const [companyID] = await pool.execute(
        "SELECT ID FROM company WHERE Name = ?",
        [Company]
      );
      const [rows, fields] = await pool.execute(
        "INSERT INTO user (FirstName, LastName, CompanyID, Password, PhoneNumber, Email) VALUES(?, ?, ?, ?, ?, ?);",
        [FirstName, LastName, !companyID.ID, hashedPassword, PhoneNumber, Email]
      );
      return rows.insertId;
    } catch (err) {
      console.error(new Date(), "SignUpManager", err);
      return null;
    }
  }

  async hashPassword(password: string) {
    const salt = randomBytes(16).toString("hex");
    const buf = (await scryptSync(password, salt, 64)) as Buffer;
    return `${buf.toString("hex")}.${salt}`;
  }
  generateAccessToken = (user: User): string => {
    return jwt.sign(
      {
        Email: user.Email,
        ID: user.ID,
        Name: user.FirstName,
        Role: user.Role,
      },
      config.get("jwt.passphase")!,
      { expiresIn: "5h" }
    );
  };

  async comparePassword(
    storedPassword: string,
    suppliedPassword: string
  ): Promise<boolean> {
    // split() returns array
    const [hashedPassword, salt] = storedPassword.split(".");
    // we need to pass buffer values to timingSafeEqual
    const hashedPasswordBuf = Buffer.from(hashedPassword, "hex");
    // we hash the new sign-in password
    const suppliedPasswordBuf = (await scryptSync(
      suppliedPassword,
      salt,
      64
    )) as Buffer;
    // compare the new supplied password with the stored hashed password
    return timingSafeEqual(hashedPasswordBuf, suppliedPasswordBuf);
  }
}
const userManager = new UserManager();
export default userManager;
```

</details>