This is where we keep track of major bugs we experienced and how we can fix them

## Android build does not open on Android 14 because of Storage Permission
This bug caused the application to not run on devices and display the message: 
> Permission Required <br>
> You must approve this permission in app settings: <br>
> Storage

This was fixed by adding a file to override the build settings called ManifestRequirementsOverride.txt that included these lines of text
> \<uses-sdk android:minSdkVersion="9" android:targetSdkVersion="31"> <br>
> android.permission.WRITE_EXTERNAL_STORAGE  <br>
> android.permission.READ_EXTERNAL_STORAGE 

This essentially forced the android device to configure the storage permissions when installed and fixed the pop-up

## Android application crashes on startup on Android 14
This bug was caused because of an issue with gradle, this was fixed by going into the Unreal Engine 5.5 directory and navigating to:
> UE_5.5/Engine/Build/Android/Java/gradle/app/gradle.build <br>

and adding this line under the dependencies header
> implementation 'androidx.work:work-runtime-ktx:2.7.0'

<img width="789" height="217" alt="image" src="https://github.com/user-attachments/assets/8768c59a-a454-4268-9bb3-54de637baf50" />

