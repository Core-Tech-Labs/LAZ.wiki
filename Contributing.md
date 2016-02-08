#Contributing

**First Thing first** you will need a compatible VM. I strongly recommended [CTLAMQ](https://atlas.hashicorp.com/RudyJessop/boxes/CTLAMQ) seeing you will need:

1. Apache or Nginx.
2. PHP 5.5 or higher (View what PHP version LAZ is [compatible with](https://travis-ci.org/Core-Tech-Labs/LAZ). )
3. MySQL 5.6. 
4. Node.js and npm. 
5. ejabberd (Don't know what it is?? [View this page](https://www.ejabberd.im/) or [this page](https://github.com/processone/ejabberd). )
6. Redis
7. New Relic (**Optional**)

To better contribute to the code base of LAZ you would need to have a solid understanding of these Laravel Function:

1. [Eloquent ORM](https://laravel.com/docs/5.1/eloquent)
2. Basic MVC Structuring
3. [Route Model Binding](https://laravel.com/docs/5.1/routing#route-model-binding)
4. View Partials
5. Gulp

##The Base

###Main Models:

1. [User](https://github.com/Core-Tech-Labs/LAZ/blob/master/app/User.php)
2. [UserData](https://github.com/Core-Tech-Labs/LAZ/blob/master/app/userData.php)
3. [UserPhotos](https://github.com/Core-Tech-Labs/LAZ/blob/master/app/UsersPhotos.php)
4. [Online](https://github.com/Core-Tech-Labs/LAZ/blob/master/app/Online.php)

**In the future we will identify what every method within a Model is used for**

###Main Controllers (Ones to keep in mind):

1. [UserController](https://github.com/Core-Tech-Labs/LAZ/blob/master/app/Http/Controllers/UserController.php) (MySQL Backend)
2. [SettingsController](https://github.com/Core-Tech-Labs/LAZ/blob/master/app/Http/Controllers/SettingsController.php) (MySQL Backend)
3. [FavController](https://github.com/Core-Tech-Labs/LAZ/blob/master/app/Http/Controllers/FavController.php) (MySQL Backend)
4. [FeedsController](https://github.com/Core-Tech-Labs/LAZ/blob/master/app/Http/Controllers/FeedsController.php) (Redis Backend)

###For Views:
For the actual View pages you can navigate to [here](https://github.com/Core-Tech-Labs/LAZ/tree/master/resources/views) see all HTML/Laravel Blade Template files.

###For Asset Files:
LAZ uses `gulpfile.js` in the root of the directory. The main editable CSS file is located [here](https://github.com/Core-Tech-Labs/LAZ/blob/master/resources/assets/css/laz.css) 

###For Users Default Profile Picture:
[AvatarCropper](https://github.com/Core-Tech-Labs/LAZ/tree/master/resources/assets/js/Avatar). `App.js` has the Main ReactClass and `AvatarCropper.js` has the extensive/supportive classes. You can Dig deeper into how it actually work by visiting [DropsOfSerenity React Avatar Cropper](https://github.com/DropsOfSerenity/react-avatar-cropper)

###For Users News Feed:
This aspect of the application is 30% complete. [PostFeed.js](https://github.com/Core-Tech-Labs/LAZ/blob/master/resources/assets/js/FeedPost/PostFeed.js) is the file that controls the NewsFeed on the Users Profile. It also uses [socket.js](https://github.com/Core-Tech-Labs/LAZ/blob/master/socket.js) and [FeedPost.php](https://github.com/Core-Tech-Labs/LAZ/blob/master/app/Events/FeedPosted.php) which is a Laravel Broadcast Event Handler.

## Submitting Pull Request:
In submitting your pull request I only ask that you test your new features and methods if you do add new ones apart from the ones that were there before you began. Pull Request are subject to code reviews and `travis.ci` builds. Make sure your build doesn't fail.