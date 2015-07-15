This bash script:
#!/usr/bin/env bash
notify-send -u critical "$(xsel -o)" "$(/home/user/myDocs/sw/translate-shell/build/trans -b :uk $(xsel -o))"

allows to send selected text and translation to system notification popup bar. 
I have used openbox rc.xml to create keybinding for this script:
    <keybind key="A-5">
      <action name="Execute">
        <startupnotify>
          <enabled>true</enabled>
          <name>/usr/bin/seltr</name>
        </startupnotify>
        <command>/usr/bin/seltr</command>
      </action>
    </keybind>

BR,
Oleksandr