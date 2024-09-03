# Project Features and Database Schema

## 1. Features

### User Authentication
- **Sign Up / Log In:** Allows users to create accounts and access the system.
- **Password Management:** Users can reset or change their passwords.
- **Session Management:** Keeps users logged in or out based on their activity.
- **Profile Management:** Users can update their name, email, and profile picture.
- **Settings System:** Manage user-specific settings and preferences.

### Music Features
- **Music Library:** A comprehensive collection of available music.
- **Music Playback:** Ability to play, pause, and control music playback.
- **Search Feature:** Find songs, albums, or artists quickly.

### Music Playback
- **Audio Streaming:** Stream audio content from the server.
- **Playback Controls:** Play, pause, skip, and adjust volume.
- **Queue Management:** Manage the list of songs to be played.

### Playlist Management
- **Playlist Management:** Create, edit, and delete playlists.
- **Recommendations:** Suggest playlists and songs based on user preferences.

### Social Features
- **Following:** Users can follow other users to see their activity and playlists.
- **Liking:** Users can like songs and playlists.
- **Sharing Music:** Share songs or playlists with others.

## 2. Music Management System

### Database Schema

#### Songs Table
Stores details about individual songs including:
- **Title**
- **Artist**
- **Album**
- **Duration**
- **Genre**

#### Albums Table
Contains information about albums and their associated songs:
- **Album Title**
- **Artist**
- **Release Date**
- **Songs** (Foreign Key linking to Songs Table)

#### Playlist Table
Stores user-created playlists:
- **Playlist Name**
- **User ID** (Foreign Key linking to Users Table)
- **Songs** (Foreign Key linking to Songs Table)

## 4. System Architecture

*Provide an overview of how the system components interact with each other, including diagrams if applicable.*
