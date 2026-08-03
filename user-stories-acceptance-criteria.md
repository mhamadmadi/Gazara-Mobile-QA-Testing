# Gazara Mobile App — User Stories & Acceptance Criteria

*(Originally authored in Jira, exported here for portfolio documentation)*

---

**As a user, I want to launch the app, So I can view the app**

Given the user is outside the app
When the user launch the app
Then the user see the logo of app

Given the user is on app
When the app transitions into next screen "Welcome screen"
Then the system should redirects the user to "Welcome screen"

Given the user is on the "Welcome Screen"
When the user click on "Get Started" button
Then the system should redirects the user to "Sign-in Method" screen

---

**As a new user, I want to choose a sign-in method (Phone Number, Google, or Facebook), So that I can access the application.**

Given the user is on Authentication Method screen
When the user select Phone number
Then the system should redirects the user to Phone Number entry screen

Given the user is on Authentication Method screen
When the user select Continue with Google
Then the system should redirects the user to Google authentication page

Given the user is on Authentication Method screen
When the user select Continue with Facebook
Then the system should redirects the user to Facebook authentication page

---

**As a user, I want to enter phone number, So I can verify my identity before using the app**

Given the user is on The Phone number entry screen
When the user select country code with entering valid phone number field
And click "Send" button
Then the system redirects the user to OTP code screen

Given the user is on The Phone number entry screen
When the user click "Send" button without entering phone number field
Then the system display an error message "Phone Number is required"

---

**As a user, I want to enter OTP verification code, so I can confirm my phone number belongs to me and access my account**

Given the user is on OTP screen
When the user enters valid OTP code
And click "Verify" button
Then the system redirects the user to Location screen

Given the user is on OTP screen
When the user enters Invalid OTP code
And click "Verify" button
Then the system display an error message "Invalid Code"

Given the user is on OTP screen
When the user click "Verify" button without entering OTP code
Then the system displays an error message "Code is required"

Given the user is on OTP screen
When the user click "Resend Code" button
Then the system send a new code to the user phone number

---

**As a new user, I want to enter governance and area location, So that the system checked my location delivered my order if i want to order online**

Given the user is on Location screen
When the user enters valid governance and area
And click "Access" button
Then the system redirects the user to "Login" screen

Given the user is on Location screen
When the user enters Invalid governance and area
And click "Access" button
Then the system display an error message "Invalid governance or area"

Given the user is on Location screen
When the user click "Access" button without entering governance
Then the system display an error message "Governance is required"

Given the user is on Location screen
When the user click "Access" button without entering area
Then the system display an error message "Area is required"

---

**As a registered user, I want to login by providing my email and password, So I Can access my account**

Given the user is on the Login screen
When the user enters valid email and password
And click "Login" button
Then the system redirects the user to Home screen

Given the user is on the Login screen
When the user enter Invalid email or password
And click "Login" button
Then the system display an error message "Invalid email or password"

Given the user is on the Login screen
When the user click "Login" button without entering email fields
Then the system display an error message "Email is required"

Given the user is on the Login screen
When the user click "Login" button without entering password fields
Then the system display an error message "Password is required"

Given the user is on the Login screen
When the user click "Signup" link
Then the system redirects the user to "Sign up" screen

---

**As a new user, I want to signup by providing username, email and password, So I can create an account and start ordering through the app**

Given the user is on the Sign up screen
When the user enters valid name, email and password fields
And click "Sign up" button
Then the system creates the account successfully

Given the user is on the Sign up screen
When the user enters Invalid email field
And click "Sign up" button
Then the system display an error message "Invalid username or email or password"

Given the user is on the Sign up screen
When the user enters Invalid password field
And click "Sign up" button
Then the system display an error message "Invalid email or password"

Given the user is on the Sign up screen
When the user click "Sign up" button without entering username field
Then the system display an error message "Username is required"

Given the user is on the Sign up screen
When the user click "Sign up" button without entering email field
Then the system display an error message "Email is required"

Given the user is on the Sign up screen
When the user click "Sign up" button without entering password field
Then the system display an error message "Password is required"

Given the user is on the Sign up screen
When the user click "Login" link
Then the system redirects the user Login screen

Given the user is on the Sign up screen
When the user enters an exist email
Then the system display an error message "Email already exists"

---

**As a registered user, I want to navigate the Home screen so that I can browse products and access different features of the application.**

Given the user is on Home screen
When the user click "Cart" icon
Then the system redirects the user to "Cart" screen

Given the user is on Home screen
When the user click "Search" icon
Then the system redirects the user to Search screen

Given the user is on Home screen
When the user click "Wishlist" icon
Then the system redirects the user to Wishlist screen

Given the user is on Home screen
When the user click "Profile" icon
Then the system redirects the user Profile screen

Given the user is on Home screen
When the user click left/right arrow icon of images
Then the system displays the next or previous image according to the user selection.

Given the user is on Home screen
When the user clicks the "+" icon on a product
Then the system redirects the user product details screen
And can view the product details and select the desired quantity

Given the user is on the Home screen
When the user enters a product name in the search bar
And presses Search
Then the system displays the matching products

Given the user is on Home screen
When the user searches for a product that does not exist
Then the system displays "No products found"

Given the user is on Home screen
When the user enters part of a product name
Then the system displays all matching products

---

**As a registered, I want to navigate the Search icon, So that I can browse for the products and make orders**

Given the user is on the Search screen
When the user selects a product from the search results
And select the product that he want
Then the system redirects the user to product details screen

Given the user is on the Search screen
When the user enters part of product name
And presses search
Then the system displays all search products

Given the user is on Search screen
When the user enters product name that doesn't exist
And presses search
Then the system displays an error message "Product not found"

Given the user is on Search screen
When the user enters valid product name
And presses search
Then the system displays the matching product

---

**As a registered user, I want to manage the products in my cart, So that I can proceed to checkout.**

Given the user is on the Cart screen
When the user click "+" or "-" button
Then the system updates the quantity of products
And updates the total price

Given the user is on the Cart screen
When the user click "X" icon
Then the system remove the selected product

Given the user is on the Cart screen
When the user click "Proceed to checkout" button
Then the system redirects the user to checkout screen

---

**As a registered user, I want to checkout through payment, So that I can place my order**

Given the user is on the Checkout screen
When the users enters valid payment information with promo code
And click "Checkout" button
Then the system place the order successfully

Given the user is on the Checkout screen
When the users enters Invalid payment information
Then the system displays an error message "Invalid payment information"

Given the user is on the Checkout screen
When the users enters Invalid promo code
Then the system displays an error message "Invalid promo code"

Given the user is on the Checkout screen
When the users click "Checkout" button without select payment option
Then the system displays an error message "Payment is required"

Given the user is on the Checkout screen
When the users click "Checkout" button without entering promo code
Then the system displays an error message "promo code is required"

---

**As a registered user, I want to receive confirmation after placing my order, So that I know my order has been submitted successfully**

Given the user has successfully placed an order
When the order is completed
Then the system displays the Order Confirmation screen

Given the user is on the Order Confirmation screen
When the user clicks "Track Order"
Then the system redirects the user to the Order Tracking screen

Given the user is on the Order Confirmation screen
When the user clicks "Back to Home"
Then the system redirects the user to the Home screen

---

**As a registered user, I want to navigate Favorite icon, So that I can view my saved products**

Given the user is on the Favorites screen
When the user click "+" or "-" button
Then the system updates the product quantity
And updates the total price

Given the user is on the Favorites screen
When the user click "X" icon
Then the system remove the selected product

Given the user is on the Favorites screen
When the user click "Add all to cart" button
Then the system move all products to Cart screen

---

**As a registered user, I want to navigate my profile, So that I can view my personal Information**

Given the user is on the profile screen
When the user click orders button
Then the system redirects the user to Order screen

Given the user is on the profile screen
When the user click Delivery location button
Then the system redirects the user to location screen

Given the user is on the profile screen
When the user click Payment button
Then the system redirects the user to Payment screen

Given the user is on the profile screen
When the user click promo code button
Then the system redirects the user to promo code screen

Given the user is on the profile screen
When the user click logout button
Then the system log the user out
And the system redirects the user to Login screen

Given the user is on the profile screen
When the user click edit icon
Then the system redirects the user to edit profile screen
