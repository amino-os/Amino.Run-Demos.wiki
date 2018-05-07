Welcome to the DCAP-Sapphire-Examples wiki!

1. License plate recognition app that reads the plate information from the picture taken on Android.
2. You can choose to run the algorithm at device or cloud server.
3. To run Cloud part, it needs to use a separate repository. The cloud docker image already exists.
4. License plate information is stored in the object and migrated via ExplicityMigrationDM between device and cloud server.
5. It assumes OpenVPN is installed in the client (Android device) and in the cloud server.

TODO: 
1. Code clean up.
2. Test whether it works with sapphire-core.jar instead of import.
