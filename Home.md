# Spotify Features and Database Schema

## 1. Features

### User Authentication
- **Sign Up / Log In:** Let's users to create accounts and access the system
- **Password Management:** Users can reset or change their passwords
- **Session Management:** Keeps users logged in or out based on their activity
- **Profile Management:** Users can update their name, email and profile picture
- **Settings System:** Manage user-specific settings and preferences

### Music Features
- **Music Library:** A collection of available music
- **Music Playback:** Ability to play, pause and control music playback
- **Search Feature:** Find songs, albums or artists quickly

### Music Playback
- **Audio Streaming:** Stream audio content from the server
- **Playback Controls:** Play, pause, skip and adjust volume
- **Queue Management:** Manage the list of songs to be played

### Playlist Management
- **Playlist Management:** Create, edit and delete playlists
- **Recommendations:** Suggest playlists and songs based on user preferences

### Social Features
- **Following:** Users can follow other users to see their activity and playlists
- **Liking:** Users can like songs and playlists
- **Sharing Music:** Share songs or playlists with others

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
- **Songs** 

#### Playlist Table
Stores user-created playlists:
- **Playlist Name**
- **User ID** 
- **Songs** 

## 3. Monetization Models

### Subscription Tiers
- **Freemium Model:** Analyze the structure of free and premium features, how they are differentiated, and the conversion strategies from free to premium
  
### Ads Management
- **Ads Management:** Ads are served to free users (audio, display)



