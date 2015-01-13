Welcome to the webjars-jel-camel wiki!

If you want to update your code without changing your tag, you can follow this steps. 
WARNING: this will delete your existing TAG

<code>
git tag -d 1.0<br>
git commit ...
git tag 1.0
git push origin :refs/tags/1.0
git push --tags
</code>
