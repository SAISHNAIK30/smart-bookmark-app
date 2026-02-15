Challenges & How I Solved Them

Supabase connection issues during deployment
When I first deployed the app to Vercel, the build failed with the error:
Error: supabaseUrl is required
I realized that I had not set the environment variables in the Vercel dashboard. Once I added NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY with the correct values from Supabase, the issue was resolved and the app deployed successfully.


Frontend CSS not applying
Initially, my app displayed only black-and-white text and had no styling, even though I had a globals.css file. I discovered that globals.css needed to be properly imported in layout.tsx. Additionally, I applied inline styles to important elements to ensure correct text color and layout.


Displaying both title and URL for bookmarks
After adding bookmarks, only the title was visible in the list, which made it hard to see the actual link. I updated the render logic to display the URL below each title and styled it subtly so that both the title and URL are clearly visible to the user.


Handling Google OAuth login and state
Managing user login state with Supabase initially caused the bookmarks to sometimes fail to load immediately. To solve this, I used supabase.auth.getSession() along with onAuthStateChange to track login status and only fetch bookmarks after the user was fully authenticated.


Adding live visuals and animations
I wanted the app to be visually appealing with a dynamic background while keeping text readable. I implemented animated “water droplets” using CSS keyframes and ensured all text remained black. Inline styles helped me control layout and visuals directly in the page for a polished look.
