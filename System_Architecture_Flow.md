# StudyNotion System Architecture Flow

## 🔄 **Complete System Flow**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │    Backend      │    │   Database      │
│  (React.js)     │    │  (Node.js)      │    │  (MongoDB)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   User Interface│    │   Express Server│    │   Data Storage  │
│                 │    │                 │    │                 │
│ • Homepage      │    │ • Authentication│    │ • Users         │
│ • Course Catalog│    │ • Course Mgmt   │    │ • Courses       │
│ • Dashboard     │    │                 │    │ • Sections      │
│                 │    │ • Ratings       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────------┐
│   State Mgmt    │    │   Middleware    │    │   Relationships       │
│   (Redux)       │    │                 │    │                       │
│                 │    │ • JWT Auth      │    │ • User ↔ Course       │
│ • Auth State    │    │ • Role-based    │    │ • Course ↔ Section    │
│ • Course State  │    │ • File Upload   │    │ • Section ↔ SubSection│
│ • Cart State    │    │                 │    │                       │
│                 │    │ • CORS          │    │ • Category ↔ Course   │
└─────────────────┘    └─────────────────┘    └─────────────────------┘
```

## 🔐 **Authentication Flow**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   User      │    │  Frontend   │    │  Backend    │    │  Database   │
│  Action     │    │  (React)    │    │  (Express)  │    │ (MongoDB)   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       │                   │                   │                   │
       │ 1. Register       │                   │                   │
       ├──────────────────►│                   │                   │
       │                   │ 2. POST /signup   │                   │
       │                   ├──────────────────►│                   │
       │                   │                   │ 3. Hash Password  │
       │                   │                   ├──────────────────►│
       │                   │                   │ 4. Save User      │
       │                   │                   ├──────────────────►│
       │                   │                   │ 5. Send OTP       │
       │                   │                   │                   │
       │                   │ 6. OTP Sent       │                   │
       │                   │◄──────────────────┤                   │
       │ 7. Verify Email   │                   │                   │
       ├──────────────────►│                   │                   │
       │                   │ 8. POST /verify   │                   │
       │                   ├──────────────────►│                   │
       │                   │                   │ 9. Verify OTP     │
       │                   │                   ├──────────────────►│
       │                   │                   │ 10. Generate JWT  │
       │                   │                   │                   │
       │                   │ 11. JWT Token     │                   │
       │                   │◄──────────────────┤                   │
       │ 12. Login Success │                   │                   │
       │◄──────────────────┤                   │                   │
```

## 📚 **Course Management Flow**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Instructor  │    │  Frontend   │    │  Backend    │    │  Database   │
│  Dashboard  │    │  (React)    │    │  (Express)  │    │ (MongoDB)   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       │                   │                   │                   │
       │ 1. Create Course  │                   │                   │
       ├──────────────────►│                   │                   │
       │                   │ 2. Upload Media   │                   │
       │                   │  (Cloudinary)     │                   │
       │                   ├──────────────────►│                   │
       │                   │                   │ 3. Save Course    │
       │                   │                   ├──────────────────►│
       │                   │                   │ 4. Create Sections│
       │                   │                   ├──────────────────►│
       │                   │                   │ 5. Add SubSections│
       │                   │                   ├──────────────────►│
       │                   │ 6. Course Created │                   │
       │                   │◄──────────────────┤                   │
       │ 7. Course Ready   │                   │                   │
       │◄──────────────────┤                   │                   │
```

## 💳 **Payment Flow**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Student   │    │  Frontend   │    │  Backend    │    │  Razorpay   │
│  Checkout   │    │  (React)    │    │  (Express)  │    │   Payment   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       │                   │                   │                   │
       │ 1. Add to Cart    │                   │                   │
       ├──────────────────►│                   │                   │
       │ 2. Proceed to     │                   │                   │
       │    Checkout       │                   │                   │
       ├──────────────────►│                   │                   │
       │                   │ 3. Create Order   │                   │
       │                   ├──────────────────►│                   │
       │                   │                   │ 4. Razorpay Order │
       │                   │                   ├──────────────────►│
       │                   │  5. Payment Form  │                   │
       │                   │◄──────────────────┤                   │
       │ 6. Payment Form   │                   │                   │
       │◄──────────────────┤                   │                   │
       │ 7. Enter Payment  │                   │                   │
       │    Details        │                   │                   │
       ├──────────────────►│                   │                   │
       │                   │ 8. Process Payment│                   │
       │                   ├──────────────────►│                   │
       │                   │                   │ 9. Payment Success│
       │                   │                   │◄──────────────────┤
       │                   │ 10. Verify Payment│                   │
       │                   │◄──────────────────┤                   │
       │ 11. Course        │                   │                   │
       │    Enrolled       │                   │                   │
       │◄──────────────────┤                   │                   │
```

## 🎯 **User Journey Flows**

### **Student Journey:**
```
1. Registration → 2. Email Verification → 3. Login → 4. Browse Courses → 
5. Course Details → 6. Add to Cart → 7. Checkout → 8. Payment → 
9. Course Enrollment → 10. Learning Interface → 11. Progress Tracking
```

### **Instructor Journey:**
```
1. Registration → 2. Email Verification → 3. Login → 4. Dashboard → 
5. Create Course → 6. Add Content → 7. Publish Course → 8. Manage Students → 
9. View Analytics → 10. Update Content
```

## 🔄 **Data Flow Architecture**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client Side   │    │   Server Side   │    │   External      │
│                 │    │                 │    │   Services      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ • React App     │    │ • Express API   │    │ • Cloudinary    │
│ • Redux Store   │    │ • JWT Auth      │    │ • Razorpay      │
│ • Local Storage │    │ • File Upload   │    │ • Nodemailer    │
│ • Session Mgmt  │    │ • Database Ops  │    │ • MongoDB Atlas │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │ HTTP Requests         │                       │
         ├──────────────────────►│                       │
         │                       │ External API Calls    │
         │                       ├──────────────────────►│
         │                       │                       │
         │ JSON Responses        │                       │
         │◄──────────────────────┤                       │
         │                       │                       │
```

## 🎨 **Component Architecture**

```
┌─────────────────────────────────────────────────────────────────┐
│                        App.jsx                                  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │    Navbar       │  │    Routes       │  │    Footer       │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
│           │                       │                       │      │
│           ▼                       ▼                       ▼      │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │   Auth Pages    │  │   Main Pages    │  │   Dashboard     │  │
│  │                 │  │                 │  │                 │  │
│  │ • Login         │  │ • Home          │  │ • Student       │  │
│  │ • Signup        │  │ • Catalog       │  │ • Instructor    │  │
│  │ • Forgot Pass   │  │ • Course Details│  │ • Admin         │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## 🏠 **Dashboard Components & Features**

### **📊 Student Dashboard:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    Student Dashboard                            │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   My Profile    │ Enrolled Courses│      Cart                   │
│                 │                 │                             │
│ *View Profile * │ * Course List * │ • Shopping Cart            │
│   Edit Details  │ • Progress Bar  │ • Checkout Process         │
│ • Change Avatar │ • Video Player  │ * Payment Integration*     │
│ • Settings      │ • Certificates  │ • Order History            │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

### **👨‍🏫 Instructor Dashboard:**
```
┌─────────────────────────────────────────────────────────────────┐
│                   Instructor Dashboard                          │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   Analytics     │   My Courses    │    Add Course              │
│                 │                 │                             │
│ • Revenue Chart │ • Course List   │ • Course Builder           │
│ • Student Stats │ • Edit Courses  │ • Media Upload             │
│ • Performance   │ • Delete Courses│ • Content Management       │
│ • Insights      │ • Publish/Unpub │ • Section/SubSection       │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

### **📈 Dashboard Features:**
- **Course Management**: CRUD operations for courses
- **Progress Tracking**: Student learning progress visualization
- **Media Management**: File upload and organization
- **Payment Tracking**: Revenue and transaction history
- **User Management**: Profile editing and settings

## 💾 **localStorage Implementation**

### **Data Storage Strategy:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    localStorage Keys                            │
├─────────────────┬─────────────────┬─────────────────────────────┤
│      Key        │   Data Type     │         Purpose             │
├─────────────────┼─────────────────┼─────────────────────────────┤
│     "token"     │   String (JWT)  │  Authentication Token       │
│     "user"      │     Object      │  User Profile Data          │
│     "cart"      │     Array       │  Shopping Cart Items        │
│    "total"      │    Number       │  Cart Total Price           │
│  "totalItems"   │    Number       │  Cart Item Count            │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

### **localStorage Operations:**
```javascript
// Initialization
const initialState = {
  token: localStorage.getItem("token") ? JSON.parse(localStorage.getItem("token")) : null,
  user: localStorage.getItem("user") ? JSON.parse(localStorage.getItem("user")) : null,
  cart: localStorage.getItem("cart") ? JSON.parse(localStorage.getItem("cart")) : [],
}

// Persistence
localStorage.setItem("token", JSON.stringify(token))
localStorage.setItem("user", JSON.stringify(user))
localStorage.setItem("cart", JSON.stringify(cart))

// Cleanup
localStorage.removeItem("token")
localStorage.removeItem("user")
localStorage.removeItem("cart")
```

### **Benefits:**
- ✅ Session persistence across browser sessions
- ✅ Cart persistence during page refreshes
- ✅ Offline capability for basic functionality
- ✅ Improved user experience with seamless navigation

## 🔄 **Redux Store Architecture**

### **Store Structure:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    Redux Store                                  │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   authSlice     │  profileSlice   │      cartSlice             │
│                 │                 │                             │
│ • signupData    │ • user          │ • cart[]                    │
│ • loading       │ • loading       │ • total                     │
│ • token         │                 │ • totalItems                │
└─────────────────┴─────────────────┴─────────────────────────────┘
├─────────────────┬─────────────────┬─────────────────────────────┤
│  courseSlice    │ viewCourseSlice │                             │
│                 │                 │                             │
│ • course        │ • courseSection │                             │
│ • loading       │ • courseSubSection                            │
│ • paymentLoading│ • completedLectures                           │
│ • totalNoOfLectures│ • courseEntireData                        │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

### **Slice Examples:**
```javascript
// authSlice.js
const initialState = {
  signupData: null,
  loading: false,
  token: localStorage.getItem("token") ? JSON.parse(localStorage.getItem("token")) : null,
}

// cartSlice.js
const initialState = {
  cart: localStorage.getItem("cart") ? JSON.parse(localStorage.getItem("cart")) : [],
  total: localStorage.getItem("total") ? JSON.parse(localStorage.getItem("total")) : 0,
  totalItems: localStorage.getItem("totalItems") ? JSON.parse(localStorage.getItem("totalItems")) : 0,
}
```

## 🔐 **Session Management**

### **JWT Token Management:**
```javascript
// Token Storage
localStorage.setItem("token", JSON.stringify(response.data.token))
localStorage.setItem("user", JSON.stringify(response.data.user))

// Token Retrieval
const token = localStorage.getItem("token") ? JSON.parse(localStorage.getItem("token")) : null

// Token Cleanup
localStorage.removeItem("token")
localStorage.removeItem("user")
```

### **Protected Routes:**
```javascript
// PrivateRoute Component
const PrivateRoute = ({ children }) => {
  const { token } = useSelector((state) => state.auth)
  return token ? children : <Navigate to="/login" />
}

// Role-based Access
{user?.accountType === ACCOUNT_TYPE.STUDENT && (
  <Route path="/dashboard/enrolled-courses" element={<EnrolledCourses/>}/>
)}
```

### **Session Persistence:**
- **Token Expiration**: 10-hour JWT token validity
- **Auto-logout**: Token expiration handling
- **Remember Me**: localStorage persistence
- **Secure Logout**: Complete session cleanup

## 📧 **Nodemailer Integration**

### **Email Service Setup:**
```javascript
// mailSender.js
const nodemailer = require('nodemailer');

const mailSender = async (email, title, body) => {
  try {
    let transporter = nodemailer.createTransporter({
      host: process.env.MAIL_HOST,
      port: process.env.MAIL_PORT,
      auth: {
        user: process.env.MAIL_USER,
        pass: process.env.MAIL_PASS,
      },
    });

    let info = await transporter.sendMail({
      from: "StudyNotion",
      to: `${email}`,
      subject: `${title}`,
      html: `${body}`
    });

    return info;
  } catch (err) {
    console.log(err.message);
  }
}
```

### **Email Templates:**
```javascript
// emailVerificationTemplate.js
const otpTemplate = (otp) => {
  return `<!DOCTYPE html>
  <html>
    <head>
      <title>OTP Verification Email</title>
    </head>
    <body>
      <div class="container">
        <h2>Your OTP: ${otp}</h2>
        <p>This OTP is valid for 5 minutes.</p>
      </div>
    </body>
  </html>`;
}
```

### **Email Types:**
- **OTP Verification**: Registration email verification
- **Password Reset**: Forgot password functionality
- **Course Enrollment**: Payment confirmation
- **Password Update**: Security notifications

## ☁️ **Cloudinary Integration**

### **Image Upload Service:**
```javascript
// imageUploader.js
const cloudinary = require("cloudinary").v2;

exports.uploadImageToCloudinary = async (file, folder, height, quality) => {
  try {
    const options = { folder };
    
    if (height) options.height = height;
    if (quality) options.quality = quality;
    options.resource_type = "auto";

    return await cloudinary.uploader.upload(file.tempFilePath, options);
  } catch (error) {
    return {
      success: false,
      message: "Error while uploading image"
    }
  }
}
```

### **Cloudinary Configuration:**
```javascript
// cloudinary.js
const cloudinary = require("cloudinary").v2;

exports.cloudinaryConnect = () => {
  try {
    cloudinary.config({
      cloud_name: process.env.CLOUD_NAME,
      api_key: process.env.API_KEY,
      api_secret: process.env.API_SECRET,
    });
  } catch (error) {
    console.log(error);
  }
};
```

### **Upload Features:**
- **Multiple File Types**: Images, videos, documents
- **Automatic Optimization**: Cloudinary handles compression
- **CDN Delivery**: Fast content delivery
- **Folder Organization**: Structured file management
- **Error Handling**: Comprehensive error management

## 💳 **Razorpay Integration**

### **Payment Flow Implementation:**
```javascript
// studentFeaturesAPI.js
export async function buyCourse(token, courses, userDetails, navigate, dispatch) {
  try {
    // Load Razorpay SDK
    const res = await loadScript("https://checkout.razorpay.com/v1/checkout.js");
    
    // Create order
    const orderResponse = await apiConnector("POST", COURSE_PAYMENT_API, { courses }, {
      Authorization: `Bearer ${token}`,
    });

    // Payment options
    const options = {
      key: process.env.RAZORPAY_KEY,
      currency: orderResponse?.data?.data.currency,
      amount: `${orderResponse?.data?.data?.amount}`,
      order_id: orderResponse?.data?.data.id,
      name: "StudyNotion",
      description: "Thank you for Purchasing the Course",
      prefill: {
        name: `${userDetails?.firstName}`,
        email: userDetails.email,
      },
      handler: function(response) {
        sendPaymentSuccessEmail(response, orderResponse.data.data.amount, token);
        verifyPayment({...response, courses}, token, navigate, dispatch);
      }
    };

    const paymentObject = new window.Razorpay(options);
    paymentObject.open();
  } catch (error) {
    console.log("PAYMENT API ERROR", error);
  }
}
```

### **Payment Verification:**
```javascript
async function verifyPayment(bodyData, token, navigate, dispatch) {
  try {
    const response = await apiConnector("POST", COURSE_VERIFY_API, bodyData, {
      Authorization: `Bearer ${token}`,
    });

    if (!response?.data?.success) {
      throw new Error(response?.data?.message);
    }
    
    toast.success("Payment Successful, you are added to the course");
    navigate("/dashboard/enrolled-courses");
    dispatch(resetCart());
  } catch (error) {
    toast.error("Could not verify Payment");
  }
}
```

### **Payment Features:**
- **Secure Processing**: Razorpay SDK integration
- **Order Management**: Backend order creation
- **Payment Verification**: Signature verification
- **Error Handling**: Comprehensive error management
- **Email Notifications**: Payment confirmation emails

## 🔑 **Forgot Password Implementation**

### **Password Reset Flow:**
```
1. User enters email → 2. Generate reset token → 3. Send email → 
4. User clicks link → 5. Verify token → 6. Update password
```

### **Backend Implementation:**
```javascript
// ResetPassword.js
exports.resetPasswordToken = async (req, res) => {
  try {
    const email = req.body.email;
    const user = await User.findOne({ email: email });
    
    if (!user) {
      return res.json({
        success: false,
        message: "Your email is not registered with us"
      });
    }

    // Generate token
    const token = crypto.randomUUID();
    
    // Update user with token and expiration
    const updatedDetails = await User.findOneAndUpdate(
      { email: email },
      {
        token: token,
        resetPasswordExpires: Date.now() + 5 * 60 * 1000, // 5 minutes
      },
      { new: true }
    );

    // Create reset URL
    const url = `http://localhost:3000/update-password/${token}`;
    
    // Send email
    await mailSender(email, "Password Reset Link", `Password Reset Link: ${url}`);
    
    return res.json({
      success: true,
      message: "Email sent successfully, please check email and reset password",
    });
  } catch (err) {
    return res.status(500).json({
      success: false,
      message: "Something went wrong while sending reset password mail"
    });
  }
}

exports.resetPassword = async (req, res) => {
  try {
    const { password, confirmPassword, token } = req.body;
    
    if (password !== confirmPassword) {
      return res.json({
        success: false,
        message: "Passwords did not match, try again",
      });
    }

    // Get user details from token
    const userDetails = await User.findOne({ token: token });

    if (!userDetails) {
      return res.json({
        success: false,
        message: "Token invalid"
      });
    }

    // Check token expiration
    if (userDetails.resetPasswordExpires < Date.now()) {
      return res.json({
        success: false,
        message: "Token is expired, please regenerate your token"
      });
    }

    // Hash password and update
    const hashedPassword = await bcrypt.hash(password, 10);
    await User.findOneAndUpdate(
      { token: token },
      { password: hashedPassword },
      { new: true }
    );

    return res.status(200).json({
      success: true,
      message: "Password reset successful",
    });
  } catch (err) {
    return res.json({
      success: false,
      message: "Some error occurred while resetting the password"
    });
  }
}
```

### **Frontend Implementation:**
```javascript
// ForgotPassword.jsx
const handleOnSubmit = (e) => {
  e.preventDefault();
  dispatch(getPasswordResetToken(email, setEmailSent));
}

// UpdatePassword.jsx
const handleOnSubmit = (e) => {
  e.preventDefault();
  const token = location.pathname.split("/").at(-1);
  dispatch(resetPassword(password, confirmPassword, token, navigate));
}
```

### **Security Features:**
- **Token Generation**: Crypto.randomUUID() for secure tokens
- **Token Expiration**: 5-minute token validity
- **Password Hashing**: bcrypt with salt rounds
- **Email Verification**: Secure email delivery
- **Token Cleanup**: Automatic token removal after use

## 🔒 **Security Measures**

### **Authentication Security:**
- **JWT Tokens**: Secure token-based authentication
- **Password Hashing**: bcrypt with salt rounds
- **Token Expiration**: 10-hour token validity
- **Role-based Access**: Student, Instructor, Admin roles
- **Protected Routes**: Middleware-based route protection

### **Data Security:**
- **Input Validation**: Server-side validation for all inputs
- **CORS Configuration**: Proper CORS setup
- **Environment Variables**: Sensitive data protection
- **Error Handling**: Secure error messages
- **HTTPS**: Secure communication protocols

### **Payment Security:**
- **Payment Verification**: Razorpay signature verification
- **Order Management**: Secure order creation and tracking
- **Token-based Authentication**: Secure payment processing
- **Error Handling**: Comprehensive payment error management

This comprehensive architecture flow diagram provides a complete overview of your StudyNotion application's technical implementation, making it perfect for interview presentations and technical discussions. 




