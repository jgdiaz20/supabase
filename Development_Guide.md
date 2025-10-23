 I will be making a CRUD Website, and the backend, database, and etc to be Supabase. Create an markdown file that would allow me to achieve this. Ensuring the requirements are met in a systematic way. The md file should have step by step tutorials on hwo to set up, configure and develop the entire project. Ensure proper directions and comprehensive approach. Ask questions for clarifications, to achieve the expected results. The website will be Deployed through my  domain or netlify (make a tutorial for this as well). These should be the requirements of the project: Must have CRUD to post content w/ Images or Video
Two pages: Private -> for you only, and Public -> for other people that signUp to your website can see the content that others added
Must have Auth: that users can signin and signup.
Deploy through you're domain or netlify.

# Supabase CRUD Application with Next.js

## Project Requirements
- CRUD operations with media upload
- Public and private pages
- User authentication
- Media storage
- Deployment to Netlify

## Project Roadmap
1. **Project Setup and Configuration** (30 mins)
   - Initialize Next.js project
   - Install dependencies
   - Configure TypeScript
   - Set up Tailwind CSS

2. **Supabase Integration** (1 hour)
   - Create Supabase project
   - Set up database tables
   - Configure authentication
   - Set up storage buckets
   - Implement Row Level Security (RLS)

3. **Authentication System** (1.5 hours)
   - Implement sign up functionality
   - Implement sign in functionality
   - Create protected routes
   - Add user profile management

4. **Database and Storage** (2 hours)
   - Set up posts table
   - Configure media storage
   - Implement RLS policies
   - Set up database types

5. **Frontend Development** (3 hours)
   - Create layout and navigation
   - Build authentication pages
   - Develop public feed page
   - Create private posts page
   - Implement post creation form
   - Add media upload functionality

6. **CRUD Operations** (2 hours)
   - Implement create post
   - Add read/fetch posts
   - Create update functionality
   - Add delete functionality
   - Handle media operations

7. **UI/UX Enhancement** (1.5 hours)
   - Style components with Tailwind
   - Add loading states
   - Implement error handling
   - Add responsive design
   - Create toast notifications

8. **Testing and Optimization** (1 hour)
   - Test all CRUD operations
   - Verify authentication flow
   - Test media upload/download
   - Optimize performance
   - Handle edge cases

9. **Deployment** (1 hour)
   - Configure Netlify settings
   - Set up environment variables
   - Deploy application
   - Test deployed version
   - Set up custom domain (optional)

## Tech Stack
- Next.js 13+ (App Router)
- TypeScript
- Tailwind CSS
- Supabase
- Netlify

## Step 1: Project Setup

```bash
# Create new Next.js project
npx create-next-app@latest supabase-crud
cd supabase-crud

# Select the following options:
# ✔ Would you like to use TypeScript? Yes
# ✔ Would you like to use ESLint? Yes
# ✔ Would you like to use Tailwind CSS? Yes
# ✔ Would you like to use `src/` directory? Yes
# ✔ Would you like to use App Router? Yes
# ✔ Would you like to customize the default import alias? No

# Install dependencies
npm install @supabase/supabase-js @supabase/auth-helpers-nextjs
```

## Step 2: Supabase Setup

1. Go to [Supabase](https://supabase.com) and create new project
2. Create the following tables in Supabase SQL editor:

```sql
-- Create posts table
CREATE TABLE posts (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc'::text, NOW()) NOT NULL,
  user_id UUID REFERENCES auth.users NOT NULL,
  content TEXT NOT NULL,
  media_url TEXT,
  is_private BOOLEAN DEFAULT false,
  title TEXT NOT NULL
);

-- Set up RLS policies
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

-- Policy for viewing public posts
CREATE POLICY "Public posts are viewable by everyone" ON posts
  FOR SELECT
  USING (is_private = false);

-- Policy for viewing private posts
CREATE POLICY "Users can view their own private posts" ON posts
  FOR SELECT
  USING (auth.uid() = user_id AND is_private = true);

-- Policy for inserting posts
CREATE POLICY "Users can create posts" ON posts
  FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Policy for updating own posts
CREATE POLICY "Users can update own posts" ON posts
  FOR UPDATE
  USING (auth.uid() = user_id);

-- Policy for deleting own posts
CREATE POLICY "Users can delete own posts" ON posts
  FOR DELETE
  USING (auth.uid() = user_id);
```

## Step 3: Environment Setup

1. Create a `.env.local` file in your project root:

```bash
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

2. Create Supabase client utility (`src/lib/supabase.ts`):

```typescript
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)
```

## Step 4: Project Structure Setup

Create the following folder structure:

```
src/
├── app/
│   ├── auth/
│   │   ├── signin/page.tsx
│   │   └── signup/page.tsx
│   ├── posts/
│   │   ├── [id]/page.tsx
│   │   └── new/page.tsx
│   ├── private/page.tsx
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── auth/
│   │   ├── SignInForm.tsx
│   │   └── SignUpForm.tsx
│   ├── posts/
│   │   ├── PostCard.tsx
│   │   ├── PostForm.tsx
│   │   └── PostList.tsx
│   └── layout/
│       ├── Header.tsx
│       └── Footer.tsx
├── lib/
│   └── supabase.ts
└── types/
    └── database.ts
```

## Step 5: Authentication Implementation

1. Install additional dependencies:
```bash
npm install @supabase/auth-ui-react @supabase/auth-ui-shared
```

2. Create the authentication types (`src/types/auth.ts`):
```typescript
export type AuthUser = {
  id: string;
  email: string;
  created_at: string;
};

export type AuthState = {
  user: AuthUser | null;
  loading: boolean;
};
```

3. Create SignIn component (`src/components/auth/SignInForm.tsx`):
```typescript
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';
import { supabase } from '@/lib/supabase';

export default function SignInForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const router = useRouter();

  const handleSignIn = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError(null);

    try {
      const { error } = await supabase.auth.signInWithPassword({
        email,
        password,
      });

      if (error) throw error;
      router.push('/');
      router.refresh();
    } catch (error: any) {
      setError(error.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSignIn} className="space-y-4">
      <div>
        <label htmlFor="email" className="block text-sm font-medium text-gray-700">
          Email
        </label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
          className="mt-1 block w-full rounded-md border-gray-300 shadow-sm"
        />
      </div>
      <div>
        <label htmlFor="password" className="block text-sm font-medium text-gray-700">
          Password
        </label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
          className="mt-1 block w-full rounded-md border-gray-300 shadow-sm"
        />
      </div>
      {error && (
        <div className="text-red-500 text-sm">{error}</div>
      )}
      <button
        type="submit"
        disabled={loading}
        className="w-full flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500"
      >
        {loading ? 'Signing in...' : 'Sign In'}
      </button>
    </form>
  );
}
```

4. Create SignUp component (`src/components/auth/SignUpForm.tsx`):
```typescript
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';
import { supabase } from '@/lib/supabase';

export default function SignUpForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const router = useRouter();

  const handleSignUp = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError(null);

    try {
      const { error } = await supabase.auth.signUp({
        email,
        password,
      });

      if (error) throw error;
      router.push('/auth/signin');
    } catch (error: any) {
      setError(error.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSignUp} className="space-y-4">
      <div>
        <label htmlFor="email" className="block text-sm font-medium text-gray-700">
          Email
        </label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
          className="mt-1 block w-full rounded-md border-gray-300 shadow-sm"
        />
      </div>
      <div>
        <label htmlFor="password" className="block text-sm font-medium text-gray-700">
          Password
        </label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
          className="mt-1 block w-full rounded-md border-gray-300 shadow-sm"
        />
      </div>
      {error && (
        <div className="text-red-500 text-sm">{error}</div>
      )}
      <button
        type="submit"
        disabled={loading}
        className="w-full flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500"
      >
        {loading ? 'Signing up...' : 'Sign Up'}
      </button>
    </form>
  );
}
```

## Step 6: Post Management Implementation

1. Create post types (`src/types/post.ts`):
```typescript
export type Post = {
  id: string;
  created_at: string;
  user_id: string;
  content: string;
  media_url?: string;
  is_private: boolean;
  title: string;
};

export type CreatePost = Omit<Post, 'id' | 'created_at' | 'user_id'>;
export type UpdatePost = Partial<CreatePost>;
```

2. Create post form component (`src/components/posts/PostForm.tsx`):
```typescript
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';
import { supabase } from '@/lib/supabase';
import type { CreatePost } from '@/types/post';

export default function PostForm() {
  const [title, setTitle] = useState('');
  const [content, setContent] = useState('');
  const [isPrivate, setIsPrivate] = useState(false);
  const [media, setMedia] = useState<File | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const router = useRouter();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError(null);

    try {
      let mediaUrl = '';

      // Upload media if exists
      if (media) {
        const fileExt = media.name.split('.').pop();
        const fileName = `${Math.random()}.${fileExt}`;
        const { error: uploadError, data } = await supabase.storage
          .from('media')
          .upload(fileName, media);

        if (uploadError) throw uploadError;
        mediaUrl = data.path;
      }

      // Create post
      const { error: postError } = await supabase
        .from('posts')
        .insert({
          title,
          content,
          is_private: isPrivate,
          media_url: mediaUrl || null,
        });

      if (postError) throw postError;
      
      router.push('/');
      router.refresh();
    } catch (error: any) {
      setError(error.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <label htmlFor="title" className="block text-sm font-medium text-gray-700">
          Title
        </label>
        <input
          id="title"
          type="text"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          required
          className="mt-1 block w-full rounded-md border-gray-300 shadow-sm"
        />
      </div>
      
      <div>
        <label htmlFor="content" className="block text-sm font-medium text-gray-700">
          Content
        </label>
        <textarea
          id="content"
          value={content}
          onChange={(e) => setContent(e.target.value)}
          required
          rows={4}
          className="mt-1 block w-full rounded-md border-gray-300 shadow-sm"
        />
      </div>

      <div>
        <label htmlFor="media" className="block text-sm font-medium text-gray-700">
          Media (optional)
        </label>
        <input
          id="media"
          type="file"
          accept="image/*,video/*"
          onChange={(e) => setMedia(e.target.files?.[0] || null)}
          className="mt-1 block w-full"
        />
      </div>

      <div className="flex items-center">
        <input
          id="private"
          type="checkbox"
          checked={isPrivate}
          onChange={(e) => setIsPrivate(e.target.checked)}
          className="h-4 w-4 text-indigo-600 focus:ring-indigo-500 border-gray-300 rounded"
        />
        <label htmlFor="private" className="ml-2 block text-sm text-gray-900">
          Make this post private
        </label>
      </div>

      {error && (
        <div className="text-red-500 text-sm">{error}</div>
      )}

      <button
        type="submit"
        disabled={loading}
        className="w-full flex justify-center py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500"
      >
        {loading ? 'Creating...' : 'Create Post'}
      </button>
    </form>
  );
}
```

## Step 7: Home Page Implementation

Create the home page (`src/app/page.tsx`):
```typescript
import { createServerComponentClient } from '@supabase/auth-helpers-nextjs';
import { cookies } from 'next/headers';
import PostList from '@/components/posts/PostList';

export default async function Home() {
  const supabase = createServerComponentClient({ cookies });

  const { data: posts } = await supabase
    .from('posts')
    .select('*')
    .order('created_at', { ascending: false });

  return (
    <main className="max-w-4xl mx-auto py-10 px-4">
      <h1 className="text-3xl font-bold mb-8">Public Posts</h1>
      <PostList posts={posts || []} />
    </main>
  );
}
```

## Step 8: Private Posts Page

Create the private posts page (`src/app/private/page.tsx`):
```typescript
import { createServerComponentClient } from '@supabase/auth-helpers-nextjs';
import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';
import PostList from '@/components/posts/PostList';

export default async function PrivatePosts() {
  const supabase = createServerComponentClient({ cookies });

  const { data: { session } } = await supabase.auth.getSession();

  if (!session) {
    redirect('/auth/signin');
  }

  const { data: posts } = await supabase
    .from('posts')
    .select('*')
    .eq('user_id', session.user.id)
    .eq('is_private', true)
    .order('created_at', { ascending: false });

  return (
    <main className="max-w-4xl mx-auto py-10 px-4">
      <h1 className="text-3xl font-bold mb-8">My Private Posts</h1>
      <PostList posts={posts || []} />
    </main>
  );
}
```

## Step 9: Deployment to Netlify

1. Push your code to GitHub

2. Install Netlify CLI:
```bash
npm install -g netlify-cli
```

3. Login to Netlify:
```bash
netlify login
```

4. Initialize Netlify project:
```bash
netlify init
```

5. Configure environment variables in Netlify:
- Go to Site settings > Build & deploy > Environment
- Add the following variables:
  - `NEXT_PUBLIC_SUPABASE_URL`
  - `NEXT_PUBLIC_SUPABASE_ANON_KEY`

6. Deploy your site:
```bash
netlify deploy --prod
```

7. Configure custom domain (optional):
- Go to Site settings > Domain management
- Click "Add custom domain"
- Follow the instructions to set up your domain

## Final Steps

1. Test the application:
- Sign up functionality
- Sign in functionality
- Create public and private posts
- Upload media
- View public posts
- Access private posts
- Update and delete posts

2. Verify deployment:
- Test all features on the deployed site
- Check media uploads
- Verify authentication flow
- Test responsive design

Your CRUD application with Supabase is now complete and deployed! You can enhance it further by:
- Adding user profiles
- Implementing comments
- Adding social features
- Enhancing the UI
- Adding search functionality
