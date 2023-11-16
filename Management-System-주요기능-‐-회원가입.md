## 📌설명
signUp.tsx 를 통해 회원가입을 할수있습니다. 유저의 인풋을 제한하여 필수 정보를 반드시 입력하게 유도하였습니다.
이렇게 입력된 정보는 axios 를 이용해 POST 방식으로 백엔드에 전달됩니다. 이후 user.manager.ts 를 통해 유저가 올바른 입력을
하였다면 DB 에 정보를 저장합니다. 이때 Password 는 crypto 라이브러리를 이용해 base_64 방식으로 인코딩하여 저장합니다.


#### 💻Code

<details>
<summary>signUp.tsx</summary>

```
import { Button, Form, Input, Select, Card } from "antd";
import { useState } from "react";
import axios from "axios";
import { Link, Route, useNavigate } from "react-router-dom";
import Swal from "sweetalert2";

const { Option } = Select;

function SignUp() {
  const navigate = useNavigate();
  const onFinish = async ({
    firstName,
    lastName,
    company,
    email,
    phoneNumber,
    password,
  }) => {
    try {
      const res = await axios.post("/auth/signup", {
        firstName,
        lastName,
        company,
        email,
        phoneNumber,
        password,
      });
      if (res.data.message === "registration Succssful") {
        Swal.fire(
          `Welcome ${firstName}`,
          "You have successfully Signed Up!",
          "success"
        );
        navigate("/login");
      } else if ((res.data.message = "Email already has been registered")) {
        Swal.fire(`Email ${email} is already exists`, "", "warning");
      }
    } catch (err) {
      console.log(err);
    }
  };

  const onFinishFailed = (errorInfo: never) => {
    console.log("Failed:", errorInfo);
  };

  const [firtName, setFirtName] = useState("");
  const [LastName, setLastName] = useState("");
  const [company, setCompany] = useState("");
  const [phoneNumber, setPhoneNumber] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState(false);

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
          title={<div style={{ fontSize: "35px", margin: "5%" }}>Sign Up</div>}
          style={{
            width: "500px",
            textAlign: "center",
            border: "2px solid gray",
          }}
        >
          <Form
            name="SignUp"
            labelCol={{ span: 8 }}
            wrapperCol={{ span: 16 }}
            style={{ maxWidth: 600 }}
            initialValues={{ remember: true }}
            onFinish={onFinish}
            onFinishFailed={onFinishFailed}
            autoComplete="off"
          >
            <Form.Item
              label="First Name"
              name="firstName"
              rules={[
                { required: true, message: "Please input your First Name!" },
              ]}
            >
              <Input
                placeholder="John"
                className="inputValue"
                onChange={(e) => setFirtName(e.target.value)}
              />
            </Form.Item>
            <Form.Item
              label="Last Name"
              name="lastName"
              rules={[
                { required: true, message: "Please input your Last Name!" },
              ]}
            >
              <Input
                placeholder="Chen"
                className="inputValue"
                onChange={(e) => setLastName(e.target.value)}
              />
            </Form.Item>
            <Form.Item label="Company" name="company">
              <Input
                placeholder="ABC Company"
                className="inputValue"
                onChange={(e) => setCompany(e.target.value)}
              />
            </Form.Item>
            <Form.Item
              label="Email"
              name="email"
              rules={[
                {
                  required: true,
                  message: "Please input valid Email address!",
                  type: "email",
                },
              ]}
            >
              <Input
                placeholder="example@gmail.com"
                className="inputValue"
                onChange={(e) => setEmail(e.target.value)}
              />
            </Form.Item>
            <Form.Item
              label="Phone Number"
              name="phoneNumber"
              rules={[
                { required: true, message: "Please input your phone number!" },
              ]}
            >
              <Input
                placeholder="+852 1234 1234"
                className="inputValue"
                onChange={(e) => setPhoneNumber(e.target.value)}
              />
            </Form.Item>

            <Form.Item
              label="Password"
              name="password"
              rules={[
                { required: true, message: "Please input your password!" },
              ]}
              hasFeedback
            >
              <Input.Password
                type="password"
                placeholder="password"
                className="inputValue"
                onChange={(e) => setPassword(e.target.value)}
              />
            </Form.Item>

            <Form.Item
              label="Confirm Password"
              name="confirm"
              dependencies={["password"]}
              hasFeedback
              rules={[
                {
                  required: true,
                  message: "Please confirm your password!",
                },
                ({ getFieldValue }) => ({
                  validator(_, value) {
                    if (!value || getFieldValue("password") === value) {
                      return Promise.resolve();
                    }
                    return Promise.reject(
                      new Error("Password does not match!")
                    );
                  },
                }),
              ]}
            >
              <Input.Password />
            </Form.Item>
            <div style={{ marginBottom: "2%" }}>
              <Button
                style={{
                  marginLeft: "13%",
                  marginRight: "3%",
                  backgroundColor: "rgb(45,68,134)",
                  color: "white",
                }}
                htmlType="submit"
              >
                Submit
              </Button>
              <Link to="/login">
                <Button>Back to Login</Button>
              </Link>
            </div>
          </Form>
        </Card>
      </div>
    </div>
  );
}

export default SignUp;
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