# Blog_CMS

Welcome to the Blog CMS (Content Management System) built with Python (Django) on the backend and a modern HTML5/CSS3/JavaScript stack on the frontend. This project provides a powerful, feature-rich blogging platform for users to create, share, and interact with content, inspired by modern platforms like Medium and Blogger.

--> Tech Stack
- Backend:
   > Python
   > Django Framework
   > Django ORM

--> Database:
   > SQLite / PostgreSQL / MySQL (Configurable)

--> Frontend:
  > HTML5, CSS3, JavaScript
  > AJAX & jQuery for dynamic page updates
  > Bootstrap for responsive UI
  > Chart.js for data visualization (Profile insights)
  > Particles.js for interactive pages background

--> Deployment:
  > Render – for full-stack deployment
  > Vercel – for frontend static hosting (optional or hybrid approach)

--> Features:
  > Elegant and modern Landing Page with animated visuals
  > Fully responsive and mobile-friendly UI
  > Dark Mode Toggle for a modern browsing experience

--> User System:
  > User Registration and Login
  > User Profiles with image and bio
  > View other users' profiles including their blogs, followers, and following count
  > Follow / Unfollow other users


# Blog Functionality:

- Create, Read, Update, Delete (CRUD) operations for blog posts
- Toolkit for Blog Creation – rich text editor and media support
- Add thumbnails to blog posts
- Filter blogs by author or use the search bar

--> Interactions:
- Like and Bookmark System for blog posts
- Commenting System – allow discussions and engagement
- Report System – users can report inappropriate content

--> Insights:
- Profile Insights Page using Chart.js:
- Track number of posts
- Follower trends
- Engagement metrics (likes/bookmarks/comments)

--> Explore & Discover:
- Search Users with auto-suggestions
- Filter Blogs by title, category, or author
- View top trending posts

## Folder Structure (Optional)

blog-cms/
├── blog/                  # Blog app
├── users/                 # User management
├── templates/             # HTML templates
├── static/                # CSS, JS, Images
├── media/                 # User-uploaded media
├── manage.py
├── requirements.txt
└── README.md


--> Deployment:
This project is deployable using:
            - Render (Backend + Frontend)
            - Vercel (Frontend only, if decoupled)
            - You can integrate environment variables, configure PostgreSQL, and enable auto-deploy from GitHub.

--> Setup Instructions
Clone the repository
git clone https://github.com/your-username/blog-cms.git
cd blog-cms
Install dependencies

pip install -r requirements.txt
Run the server

python manage.py runserver
Access the app
Visit http://localhost:8000/ in your browser.

# Author
- Dhruvrajsinh Parmar
- Python Full Stack Developer | Django Enthusiast
