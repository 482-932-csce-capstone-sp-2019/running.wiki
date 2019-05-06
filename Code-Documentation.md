# Components for Program Flow:
1. MainActivity
2. NextActivity

## Code Documentation:
### 1. MainActivity Functions:

* `public void startRun(View view)`
   * Retrieves user-input running session preferences and packages them for transfer to the next activity (NextActivity).

* `protected void onCreate(Bundle savedInstanceState)`
   * On App initialization, the "MainActivity" is set to the main stage and the animated background is started.

* MainActivity Overview:
The MainActivity is the main start-up screen, and serves to retrieve some running session goals before the user starts the run. Upon being greeted with this screen, the user can enter the desired goal pace and goal distance into the two input text fields, they also have the option of toggling the aural or haptic feedback systems on or off for the running session. From there, once the user-preferences are set, the "Start Run" button can be clicked and the program control will transfer over to the NextActivity.

### 2. NextActivity Functions:

* `public void stopRun(View view)`
   * This function stops the Aural and Haptic Feedback Systems and is the handler for the "Stop Run" Button  

* `protected void onStop()`
   * This function pauses the music from Spotify and disconnects the API connection to Spotify

* `protected void onCreate(Bundle savedInstanceState)`
   * This is the main startup function for "NextActivity". See code comments for further info on what each line(s) execute

* `public void onConnected(@Nullable Bundle bundle)`
   * This function handles the initial connection to Google Fused Location Provider, sets up the `runningStatsList`, sets up the `runningStatsList` to be embedded into a GUI List element for viewing, and location updates are now being received

* `protected void onStart()`
   * This function connects to the Google API Client and Spotify API

* `private void connected()`
   * This function enables playlist shuffling, and queues the "Neutral" Pace Playlist (Goal Pace) on connection

* `protected void onResume()`
   * This function pauses the location updates received and disconnects from the Google Fused Location API

* `private void getLastLocation()`
   * This function checks location permissions and receives current device location from Google API Client

* `private void startLocationUpdates()`
   * This function starts the location updates, specifies location accuracy, update interval, etc.

* `private int[] calculateRunningPace(double time, double distance)`
   * This function calculates user running pace in terms of minutes and seconds per mile based on time and distance

* `private void updateRunningMetrics(@NonNull Location location, @NonNull ArrayList<String> runningMetricsList)`
   * This function updates the `runningMetricsList` with all of the running metrics such as current time, user mile pace, user distance, goal mile pace, goal distance, etc.

* `public void onLocationChanged(Location location)`
   * Calculates both the user mile pace and user distance ran
   * Updates the `runningStatsList` with the most current running metric info
   * If enabled, sends haptic feedback to the user based on current running state (fast, slow, neutral)
      * Haptic feedback is sent to the user based on timing interval, `HAPTIC_FEEDBACK_INTERVAL` (set to 10 seconds)
   * If enabled, sends aural feedback to the user based on current running state (fast, slow, neutral)
      * Aural feedback is sent to the user based on timing interval, `AURAL_FEEDBACK_INTERVAL` (set to 60 seconds)
   * The current user running state is determined with a "margin window" of +/- 5 seconds in mind 
   * Once the user-set goal distance is achieved by the user, the system stops

* `private boolean checkPlayServices()`
   * This function checks if a connection with Google Play Services is possible

* `private ArrayList<String> permissionsToRequest(@NonNull ArrayList<String> wantedPermissions)`
   * This function is used for checking permissions

* `private boolean hasPermission(String permission)`
   * This function is used for checking permissions

* `public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults)`
   * This function is used to check for permissions needed by the app in order to connect to the Google Fused Location API

* NextActivity Overview:
The NextAcivity is the second screen, and starts once the user clicks the "Start Run" button in the previous screen, MainActivity. The NextActivity screen displays all of the current user running metrics in real time. The updates are done based on the `UPDATE_INTERVAL` and `FASTEST_INTERVAL` variables, which are currently set to ping device location every half second. While the running metrics are being displayed, every 10 seconds the haptic feedback system will give feedback and every 60 seconds the aural feedback system will give feedback to the user based on the current running pace of the user in relation to the user-set goal pace, signaling to them whether to speed up, slow down, or maintain current running pace. The exit conditions for the system are when the user either clicks the "Stop Run" button, or when the user achieves the goal distance.