![Icon](./public/icon.png)

# ExpoLMS - Learning Management System

Lecture Management Studio 💡

![TypeScript](https://img.shields.io/badge/TypeScript-5.x-007ACC.svg)
![Go](https://img.shields.io/badge/Go-1.27.x-00ADD8.svg)
![React](https://img.shields.io/badge/React-19.x-61DAFB.svg)
![Next](https://img.shields.io/badge/Next-16.x-black.svg)
![PostgreSQL](https://img.shields.io/badge/Postgres-18.x-316192.svg)

![Next](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white)

<!-- [![Go Reference](https://pkg.go.dev/badge/github.com/owner/repo.svg)](https://pkg.go.dev/github.com/owner/repo) -->

## Setup

```sh
git clone https://github.com/expo-cbt/expo-lms.git
cd expo-lms

npm install
npm run dev
```

## Documentation

#### Features

- Learning materials, lecture notes (DIVE&trade;, Oraku&trade;) ✅
- Assessments, assignments, grading (ExpoCBT&trade;) ✅
- Attendance tracking (SAMS&trade;, Eventra&trade;) ✅
- Result tracking ✅
- Transcripts and certificates (upCert&trade;) ❌
- Distance learning ❌
- Contact list ✅
- Forums (WhatsApp, Telegram, Discord) ☑️
- Connect:
  - Portfolios: Website, LinkedIn, Github, Kaggle, Figma
  - Social networks: Facebook, Instagram, X, YouTube, Snapchat, TikTok
- Analytics: Progress tracking and reports (Northstar Analytics&trade;) ✅
  - Leaderboards ✨
- e-Library ✨
  - Past questions (PastQ&trade;)
  - Seminars
  - Projects
  - Journals (NCS lib, Google Scholar)
  - Software download links with setup and installation guides (GitHub)
  - YouTube Videos
  - Blogs
- Live projects ✨ (Joywave&trade;)
- Integration tools (Docs, Drive, SharePoint) ☑️
- Offline support ☑️

#### Roles

- SuperAdmin
- Admin
- DepartmentHead
- Lecturer
- StudentRep
- Student

#### Models

Generic

```sh
- User (telHidden)
  - UserRole m:n
  - UserDetail 1:1
  - UserSettings 1:1
- Entity
- Role
- Permission
- RolePermission m:n
- Settings
- Notification
- AuditLog (who did what, where and when)
  - id
  - who=userId (SYSTEM | USER:userId)
  - what=action
  - narration
  - where=entity
  - recordId
  - snapshots {before, after}
  - when=createdAt
```

Core

```sh
- Faculty
- Department
- Level
- Session
- Course
  - CourseLecturer
  - ? CourseModule
```

Domain

```sh
- Student
- Lecturer
- Batch=Class (isRep)
  - BatchStudent
  - BatchLecture
  - ? BatchAssessment
  - ? BatchResource
- Lecture
  - LectureAssessment
  - LectureResource
- Attendance (batchId, lectureId, studentIds[], headCount, entryDate)
- Assessment
  - AssessmentSubmission (score, grade, remarks)
- ? Result (courseId, batchId)
  - ResultDetail
- Resource=Material
```

## Cheatsheet

#### Go

```sh
winget install GoLang.Go --source winget
go version
```

## Resources

- https://ui.shadcn.com/docs/installation/next
