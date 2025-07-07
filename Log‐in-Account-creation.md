First make sure Firebase project is connected to Flutter app!

After that in Firebase go to the console, go to your project -> Authentication -> Get started, go to the Sign-in method in the tabs, enable Email/Password and click save.

Update pubspec.yaml by adding firebase_auth to the dependencies like:
dependencies:
  // other firebase packages
  firebase_auth: ^latest

run flutter pub get

I created an new screen called auth_screen.dart for the purpose of creating user friendly login/create account UI. 

Example Creation logic in UI:
TextFormField(
                  key: const ValueKey('displayName'),
                  decoration: const InputDecoration(labelText: 'Display Name'),
                  onSaved: (val) => displayName = val!.trim(),
                  validator: (val) => val!.isEmpty ? 'Required' : null,
                ),

Example Login logic:
UserCredential userCred;
      if(isLogin){
        userCred = await FirebaseAuth.instance.signInWithEmailAndPassword(
          email: email, password: password,
        );

To Sign-out, I made a section in home_page.dart for a sign-out button with the logic:
onPressed: () async {
   await FirebaseAuth.instance.signOut();
     },
        child: const Icon(Icons.logout),
    ),
 ),
