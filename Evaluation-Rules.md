The delivery of the resolution sheet must be done trough the creation (and _push_) of the *eval1-nnnnn* branch, where **nnnnn** represents the 5 digits of your student number. For that, you should insert the following commands in the console/terminal.

* git clone \<repo-url>
* git checkout \<phase2-tag>
* git checkout -b eval1-\<number>
* Make the necessary changes
* Add the new files (e.g. git add ...) 
* git commit -am "eval1"
* git push origin eval1-\<number>

The answers to the theoretical questions should be done in separate files and should be left in the root directory of the repository.