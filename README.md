## Yego She Can - Female Entrepreneurship Learning Platform

Yego She Can is an online platform designed to empower women by offering educational courses on entrepreneurship, physical training programs, and a marketplace for soap and coffee products. The platform also includes a mentorship feature to guide learners through their entrepreneurial journey.

### Table of Contents
- Overview

- Features

- Technology Stack

- User Roles

- Dashboard Overview

### Overview
Yego She Can is dedicated to helping women, particularly those aged 30+, develop entrepreneurial skills through online courses, physical training programs, and mentorship. The platform is designed to create a holistic learning experience for women who aspire to start or scale their own businesses. It includes:

- Online Courses: Courses on accounting, sales, marketing, and design thinking.

- Physical Training: In-person courses on soap making and coffee production.

- E-commerce: A marketplace for purchasing soap and coffee products (optional MVP feature).

- Mentorship: Personalized, one-on-one mentorship with experienced entrepreneurs.

### Features
1. E-Learning Platform
- Courses: Online courses available in accounting, sales, marketing, and design thinking.

- Assignments: Learners complete assignments after each course and can earn certifications.

- Certification: Certificates are issued upon successful completion of assignments.

- Mentorship: Learners can schedule mentorship sessions to receive personalized guidance.

2. Physical Programs
- Soap & Coffee Making: In-person training available for soap and coffee production.

3. Role-Based Dashboards
- Learners: Track progress, view courses, and interact with mentors.

- Mentors: Manage courses, assignments, and interact with learners.

- Program Managers: Admins who oversee users, courses, mentors, and physical classes.

### Technology Stack
- - Frontend: Next.js, CSS

- - Backend: Node.js, Express.js

- - Database: PostgreSQL

User Roles
1. Learner
- Enroll in online courses and complete assignments.

- Earn certificates upon course completion.

- Schedule mentorship sessions for personalized support.

- Engage with course content and updates.

2. Mentor
- Create and manage courses.

- Set availability for one-on-one mentoring sessions.

- Provide feedback, grade assignments, and guide learners.

3. Program Manager (Admin)
- Manage users, courses, and mentors.

- Approve or reject applications for physical programs.

- Oversee platform operations and ensure smooth user experience.

Dashboard Overview
1. Learner Dashboard
- View completed, ongoing, and enrolled courses.

- Download earned certificates.

- Manage personal information and settings.

- Interact with notifications, announcements, and updates.

2. Mentor Dashboard
- View assigned courses and enrolled students.

- Create and manage course content and assignments.

- Set and manage availability for mentoring sessions.

- Track student progress and provide feedback.

3. Program Manager Dashboard
- View and manage all courses, mentors, and users.

- Add, remove, and assign mentors to courses.

- Manage learner applications for physical training courses.

=============================================================================================================
userRoles:
-----------------------------

1.learner
2.program manager
3.mentor

test credentials

----------------------------


learner:diane
mentor:elisate
program manager:elisa

PASSWORD:123456
==================================================================================================================
==============================QUERIES===========================================================


DO $$
BEGIN
    -- UPDATED: The 'user' role is now 'learner'.
    IF NOT EXISTS (SELECT 1 FROM pg_type WHERE typname = 'user_role') THEN
        CREATE TYPE user_role AS ENUM ('learner', 'mentor', 'program manager');
        COMMENT ON TYPE user_role IS 'Defines the possible roles a user can have within the system.';
    END IF;
    IF NOT EXISTS (SELECT 1 FROM pg_type WHERE typname = 'user_status') THEN
        CREATE TYPE user_status AS ENUM ('pending', 'active', 'disabled');
        COMMENT ON TYPE user_status IS 'Defines the account status of a user.';
    END IF;
END$$;


CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,

    -- Personal Information (Can be NULL initially for invited mentors)
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    username VARCHAR(50) UNIQUE,

    -- Core Credentials & Contact
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255), 

    -- Profile Information
    gender VARC
HAR(20),
    age INT,
    location VARCHAR(255),
    bio TEXT,
    profile_picture_url VARCHAR(255),

    -- System & Security Fields
    is_verified BOOLEAN DEFAULT FALSE,
    verification_token TEXT,
    password_reset_token TEXT,
    password_reset_expires TIMESTAMPTZ,
    
    -- Role-Based Access Control (RBAC) and Status
    -- UPDATED: Default role is now 'learner'.
    role user_role NOT NULL DEFAULT 'learner',
    status user_status NOT NULL DEFAULT 'active', -- Default is 'active' for standard registration

    -- Timestamps
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE users IS 'Stores user account information, roles, and status.';
COMMENT ON COLUMN users.role IS 'Default role for new signups is "learner".';
COMMENT ON COLUMN users.status IS 'Default status is "active" for regular signups. Invited mentors are created with "pending" status.';
COMMENT ON COLUMN users.password_hash IS 'Can be NULL for users in a "pending" invitation state.';



CREATE TABLE IF NOT EXISTS courses (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) UNIQUE NOT NULL,
    created_by INTEGER REFERENCES users(id) ON DELETE SET NULL, -- Link to the program manager who created it
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE courses IS 'Stores information about available courses.';



CREATE TABLE IF NOT EXISTS course_mentors (
    course_id INTEGER NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    mentor_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    assigned_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (course_id, mentor_id) -- Ensures a mentor can't be assigned to the same course twice.
);

COMMENT ON TABLE course_mentors IS 'Links mentors (users with role "mentor") to the courses they are assigned to.';



CREATE INDEX IF NOT EXISTS idx_users_email ON users(email);
CREATE INDEX IF NOT EXISTS idx_users_username ON users(username);
CREATE INDEX IF NOT EXISTS idx_courses_name ON courses(name);



Upload courses

-- Step 1: Create the 'resources' table.
-- It links to a course and the mentor who uploaded it.
CREATE TABLE IF NOT EXISTS resources (
    id SERIAL PRIMARY KEY,
    course_id INTEGER NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    mentor_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    description TEXT NOT NULL,
    timeline VARCHAR(255) NOT NULL,
    file_path VARCHAR(255) NOT NULL, -- Path to the stored document
    original_filename VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
COMMENT ON TABLE resources IS 'Stores metadata for course materials uploaded by mentors.';

-- Step 2: Create the 'chapters' table.
-- Each row is a chapter extracted from a resource document.
CREATE TABLE IF NOT EXISTS chapters (
    id SERIAL PRIMARY KEY,
    resource_id INTEGER NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    chapter_number INT NOT NULL,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
COMMENT ON TABLE chapters IS 'Stores individual chapters extracted from a resource document.';


Enrollments

-- Create the 'enrollments' table to track learner-course relationships.
CREATE TABLE IF NOT EXISTS enrollments (
    learner_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    course_id INTEGER NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (learner_id, course_id) -- Ensures a learner can enroll in a course only once.
);

COMMENT ON TABLE enrollments IS 'Tracks which learners are enrolled in which courses.';


Adding in uploading the image and the level

-- Create a new ENUM type for the course level for data consistency
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_type WHERE typname = 'course_level') THEN
        CREATE TYPE course_level AS ENUM ('beginner', 'intermediate', 'advanced');
    END IF;
END$$;

-- Add the new 'level' and 'image_url' columns to the 'resources' table
ALTER TABLE resources
ADD COLUMN IF NOT EXISTS level course_level NOT NULL DEFAULT 'beginner',
ADD COLUMN IF NOT EXISTS image_url VARCHAR(255);


Creating quizzes


-- Step 1: Create the 'quizzes' table
CREATE TABLE IF NOT EXISTS quizzes (
    id SERIAL PRIMARY KEY,
    resource_id INTEGER NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    chapter_id INTEGER REFERENCES chapters(id) ON DELETE CASCADE, -- Nullable for final quizzes
    is_final BOOLEAN NOT NULL DEFAULT FALSE,
    questions JSONB NOT NULL, -- To store the array of question objects
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Step 2: Add constraints to replicate Django's 'get_or_create' logic
-- A chapter can only have one quiz.
ALTER TABLE quizzes
ADD CONSTRAINT unique_chapter_quiz UNIQUE (chapter_id);

-- A resource can only have one final quiz.
-- This creates a unique index only for rows where is_final is true.
CREATE UNIQUE INDEX IF NOT EXISTS unique_final_quiz_per_resource
ON quizzes (resource_id) WHERE is_final = true;

COMMENT ON TABLE quizzes IS 'Stores AI-generated quizzes for chapters or final course assessments.';


Learner taking quizzes

-- Create the 'quiz_attempts' table to store learner's answers and results for each quiz attempt.
CREATE TABLE IF NOT EXISTS quiz_attempts (
    id SERIAL PRIMARY KEY,
    learner_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    quiz_id INTEGER NOT NULL REFERENCES quizzes(id) ON DELETE CASCADE,
    score_percentage NUMERIC(5, 2) NOT NULL, -- e.g., 80.00
    answers JSONB NOT NULL, -- Stores the user's submitted answers, e.g., {"question text": "selected answer"}
    feedback JSONB NOT NULL, -- Stores detailed feedback for each question
    attempted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    passed BOOLEAN NOT NULL DEFAULT FALSE,
    retry_after TIMESTAMPTZ -- Set if the user fails, indicating when they can retry
);

COMMENT ON TABLE quiz_attempts IS 'Tracks each attempt a learner makes on a quiz, including their answers and score.';

-- Add an index for faster lookups of a user's attempts on a specific quiz
CREATE INDEX IF NOT EXISTS idx_quiz_attempts_learner_quiz ON quiz_attempts (learner_id, quiz_id);


User Chapter Progress

-- Create the 'user_chapter_progress' table to track manually completed chapters.
-- The "IF NOT EXISTS" clause makes this script safe to run multiple times.
CREATE TABLE IF NOT EXISTS user_chapter_progress (
    learner_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    chapter_id INTEGER NOT NULL REFERENCES chapters(id) ON DELETE CASCADE,
    completed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (learner_id, chapter_id) -- Ensures a user can complete a chapter only once.
);

-- Add a comment for clarity in your database schema.
COMMENT ON TABLE user_chapter_progress IS 'Tracks when a learner manually marks a chapter as "done".';


Quizzes

-- This creates a unique index that prevents more than one row from having the
-- same resource_id while is_final is TRUE.
-- This is the database-level guarantee that you can't have duplicate final quizzes.
CREATE UNIQUE INDEX IF NOT EXISTS unique_final_quiz_for_resource
ON quizzes (resource_id)
WHERE is_final = true;


Certificates


CREATE TABLE certificates (
    id SERIAL PRIMARY KEY,
    learner_id INTEGER NOT NULL REFERENCES users(id),
    course_id INTEGER NOT NULL REFERENCES courses(id),
    issued_date DATE NOT NULL DEFAULT CURRENT_DATE,
    certificate_url VARCHAR(255) NOT NULL, -- Path to the generated PDF
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(learner_id, course_id) -- Ensures a learner can't get two certificates for the same course
);


ALTER TABLE certificates ALTER COLUMN certificate_url DROP NOT NULL;

Bookings

-- Create the 'bookings' table for mentorship sessions
CREATE TABLE IF NOT EXISTS bookings (
    id SERIAL PRIMARY KEY,
    learner_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    mentor_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    course_id INTEGER NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    time_slot VARCHAR(255) NOT NULL, -- e.g., "Monday, 10:00 AM - 10:30 AM"
    topic TEXT NOT NULL,
    status VARCHAR(20) DEFAULT 'scheduled', -- e.g., scheduled, completed, cancelled
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE bookings IS 'Stores scheduled mentorship sessions between learners and mentors.';


Mentor availability

-- Create an ENUM type for the slot status for data consistency
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_type WHERE typname = 'slot_status') THEN
        CREATE TYPE slot_status AS ENUM ('available', 'booked', 'cancelled');
    END IF;
END$$;

-- Create the 'mentor_availability' table
CREATE TABLE IF NOT EXISTS mentor_availability (
    id SERIAL PRIMARY KEY,
    mentor_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    slot_date DATE NOT NULL,
    slot_time VARCHAR(20) NOT NULL,
    status slot_status NOT NULL DEFAULT 'available',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    -- Ensures a mentor can't create the same time slot on the same date twice
    UNIQUE (mentor_id, slot_date, slot_time)
);

COMMENT ON TABLE mentor_availability IS 'Stores the time slots mentors set as available for booking.';



Updated mentorship applications

-- Create an ENUM type for the application status
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_type WHERE typname = 'application_status') THEN
        CREATE TYPE application_status AS ENUM ('pending', 'approved', 'declined');
    END IF;
END$$;

-- Create the 'mentor_applications' table
CREATE TABLE IF NOT EXISTS mentor_applications (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE, -- Ensures one application per email
    phone VARCHAR(20) NOT NULL,
    expertise TEXT NOT NULL,
    education TEXT NOT NULL,
    experience TEXT NOT NULL,
    message TEXT NOT NULL,
    cv_path VARCHAR(255), -- Path to the stored CV file
    status application_status NOT NULL DEFAULT 'pending',
    submitted_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE mentor_applications IS 'Stores applications from individuals wanting to become mentors.';


Physical program

-- Create the 'physical_programs' table
CREATE TABLE IF NOT EXISTS physical_programs (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) UNIQUE NOT NULL,
    description TEXT NOT NULL,
    duration VARCHAR(100) NOT NULL,
    schedule VARCHAR(100) NOT NULL,
    next_session VARCHAR(100) NOT NULL,
    location VARCHAR(255) NOT NULL,
    image_url VARCHAR(255),
    skills TEXT[] NOT NULL, -- Using a text array for skills
    requirements TEXT[] NOT NULL, -- Using a text array for requirements
    created_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
COMMENT ON TABLE physical_programs IS 'Stores details for hands-on, physical training programs.';

-- Create the 'physical_enrollments' table
CREATE TABLE IF NOT EXISTS physical_enrollments (
    id SERIAL PRIMARY KEY,
    learner_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    program_id INTEGER NOT NULL REFERENCES physical_programs(id) ON DELETE CASCADE,
    status VARCHAR(20) DEFAULT 'pending', -- e.g., pending, confirmed, attended
    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (learner_id, program_id) -- Learner can only enroll once
);
COMMENT ON TABLE physical_enrollments IS 'Tracks learner enrollments in physical programs.';


Video link

ALTER TABLE resources ADD COLUMN video_link TEXT;


Physical added sth
ALTER TABLE physical_programs
ALTER COLUMN next_session TYPE TIMESTAMP WITH TIME ZONE
USING next_session::timestamp;


New .env




