Bangladesh Store KSA
A lightweight, mobile-friendly grocery store and order-management web app for Bangladesh grocery products in Saudi Arabia.
Live application
Customer and admin app: https://bangladesh-store-ksa.mdhitlar111ksa.workers.dev/
GitHub repository: https://github.com/WHITE-DEVIL-CYBER-ARMY/bangladesh-store-ksa
Backend: Supabase (Authentication, PostgreSQL database, Row Level Security, Edge Functions)
The app is a web application/PWA-style website. Customers can open it in a browser and, on supported mobile browsers, add it to their home screen. It is not an Android Play Store application.
Features
Customer
Register with name, phone number, delivery address, email, and password.
Sign in, sign out, and request a password-reset email.
Browse products marked as available.
Add products to a shopping cart and change item quantities.
View the order total in Saudi Riyals (SAR).
Add an optional order note and place an order.
View recent orders and their current status.
Submit one rating/review for an order after it is marked as delivered.
Main Admin
View dashboard statistics for products, orders, customers, and staff admins.
Add, edit, hide/show, and delete products.
Maintain product category, unit, price (SAR), stock quantity, and image URL.
View orders and customer/order details.
Update order status.
View customer contact details and order history.
Read customer reviews.
Create Staff Admin accounts and manage their active status and permissions.
Staff Admin
Staff access is controlled by permissions assigned by the Main Admin. Available permission categories in the app are: - Manage Products - Manage Orders - Manage Customers - Manage Reviews - Manage Notifications
A Staff Admin only receives the management access assigned to that account. The Main Admin manages staff accounts and permissions.
Order statuses
The order-management screen supports these status values:
new
confirmed
preparing
out_for_delivery
delivered
cancelled
The customer can see the current status in My Recent Orders. A review option appears after an order is marked delivered.
Technology
HTML, CSS, and JavaScript
Supabase JavaScript client
Supabase Auth
Supabase PostgreSQL with Row Level Security (RLS)
Supabase RPC for order placement (place_store_order)
Supabase Edge Function for Staff Admin invitation/creation (staff-admin-manager)
Cloudflare Worker deployment
Repository structure
bangladesh-store-ksa/
├── index.html       # Web application
├── README.md        # Project overview and setup notes
└── USER_GUIDE.md    # Customer, Main Admin, and Staff Admin instructions
Configuration and security notes
The frontend contains a Supabase project URL and a Supabase publishable key. A publishable key is intended for browser use; it is not a substitute for database security. Access to customer and store data must be enforced by database RLS policies and trusted backend code.
Never put a Supabase service_role key, private API key, password, or other server secret in index.html or any public repository.
Keep service-role credentials only in Supabase Edge Function secrets/environment variables.
Keep RLS enabled and review policies whenever tables or features change.
Enforce authorization in database policies and Edge Functions; frontend permission checks alone are not security controls.
Do not commit .env files or secret values.
The project has had an initial RLS policy review, but this README does not certify the entire backend or Edge Function implementation as security-audited.
Deployment
The current live app is served through the Cloudflare Worker URL above. The repository contains the frontend source (index.html). Backend database schema, RLS policies, RPC functions, and Edge Function code are managed in Supabase and are not included in this repository.
When updating the app: 1. Review the changes before committing. 2. Do not replace or remove existing app functionality unintentionally. 3. Test customer registration/login, product browsing, cart/order placement, order status updates, reviews, and Main Admin/Staff Admin permissions. 4. Confirm database policies and backend authorization for any new feature.
User instructions
See USER_GUIDE.md for step-by-step instructions for customers, the Main Admin, and Staff Admins.
