Common crashes or errors, either setup issues by the user or known bugs. This is mostly a reference for Github issues.
Please feel free to add more.

### Starting nightly with wrong user account
The resulting crash is a java memory error (`hs_err_pid`). In the **latest.log** there should be:
```
Error getting Impact API token from minecraft login
java.io.IOException: /login/minecraft is not ok, it's 401
```

### My game crashes and my language is NOT English
Set your language to English. A reported solution is adding `-Duser.language=en -Duser.country=US` to your JVM arguments. This is caused by [mixin](https://github.com/SpongePowered/Mixin/issues/315)

### 


