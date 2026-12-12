<h1>Vibzcheck - A Flutter Music App</h1>

<h2>Description</h2>

This project creates a music-party app that allows users to join and interact with others in a music-listening party, utilizing `Flutter`, `Firebase/Firestore`, and `Spotify API` 

<h2>Demo & Presentation</h2>
https://www.youtube.com/watch?v=sTxo6ABH2bY

<h2>Key Features</h2>
<h3>Social Functions</h3>
Users are able to join and engage with other users in synced experiences with their own spaces to interact. 

- After creating an account and logging in, users can join lobbies via a unique lobby code, making their own, or browsing the lobby list.
- Lobbies contain their own chat room that in which users can share messages amongst each other.

<h3>Synchronized Listening and Voting</h3>
Lobbies of users can listen to the same music and sync with one another and collectively decide what song to play next.

- The current song in the list is displayed in with its relevant information including album, artist, etc. on the main screen of the lobby to all users to listen along to.
- Users can choose songs to add the the lobby's queue which is visible to the entire party.
- Once a song finishes, the party carries out a vote for the top 3 songs in the queue in which the users can vote together for the next song.

<h3>Genre & Mood Filtered Search</h3>
Users can match the mood of a party by searching by a genre or mood type when adding songs to the queue.

- Adding songs to the queue brings up a search bar and a list of results from Spotify
- Users can search by name or type in a genre such as Rock or a mood like Happy to retrieve a filtered list of songs.

<h3>Personal & Party Histories</h3>
Users can keep track of what music they've been listening to and what parties they've joined

- Lobbies have their own listed song history for easy revisiting.
- Users have their own personal queue that tracks songs from across different lobbies.
- Music is listed chronologically with timestamps.

<h2>Prereq</h2>

- Flutter SDK 3.9 or newer
- Dart SDK included with Flutter
- Android Studio or VS Code with the Flutter and Dart extensions
- An Android, iOS, or web device/emulator
- A configured Firebase project
- A Spotify Developer account and application

<h3>Installation</h3>

Clone the repository:

```bash
git clone https://github.com/TobeyG2003/musicapp.git
cd musicapp
```

Install the required packages:

```bash
flutter pub get
```

Configure Firebase:

```bash
flutterfire configure
```

Enable Email/Password authentication and create a Cloud Firestore database in the Firebase console.

Configure the Spotify application credentials and redirect URL in `lib/services/spotify_web_playback_service.dart`.

Run the app:

```bash
flutter run
```

<h2>Usage</h2>

1. Launch the app.
2. Select **Sign Up** to create an account.
3. Use **Sign In** to log in with your email and password.
4. Create or join a music party.
5. Use the party tabs to search for songs, manage the queue, chat, and view history.
6. Connect to Spotify to enable playback.
7. Open the navigation drawer to access group lists, profile settings, and app settings.


