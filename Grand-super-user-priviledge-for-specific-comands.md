For some reason, I have to put my Linux laptop to hibernate as suspend drains so much, like 4% per hour. With hibernation, no battery drain as it's basically the same as power-off. (but it restores the state when you come back)

I can run `sudo systemctl hibernate` but it's painful every time I have to enter the password. I want to override the priviledge just for this command.

There's a way.

Use polkit. It's built-in to Ubuntu. All you need to do is to create a file in a specific location. 

Just run this. Then done.

```sh
echo 'polkit.addRule(function(action, subject) {
    if (action.id == "org.freedesktop.login1.hibernate" ||
        action.id == "org.freedesktop.login1.hibernate-multiple-sessions") {
        if (subject.isInGroup("sudo") || subject.user == "'$(whoami)'") {
            return polkit.Result.YES;
        }
    }
});' | sudo tee /etc/polkit-1/rules.d/85-hibernate.rules && sudo chmod 644 /etc/polkit-1/rules.d/85-hibernate.rules
```

Then when you run
```sh
systemctl hibernate
```
It immediately takes a effect.

Maybe you can create an alias for it so that it can be a lot easier.