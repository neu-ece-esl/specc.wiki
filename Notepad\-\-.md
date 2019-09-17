# Notepad++


Windows users may want to consider [Notepad++](http://notepad-plus-plus.org/). It is a very flexible and convenient editor. However it is not a full blown IDE with project management capabilities ([link](http://sourceforge.net/apps/mediawiki/notepad-plus/index.php?title=Project_Management)).

Notepad++ comes bundled with [NppFTP](http://nppftp.sourceforge.net/), a plugin for remotely editing files. After installation of Notepad++, just open _Plugins -> NppFTP -> Show NppFTP Window_. In the appearing side window under "Settings" select "_Profile Settings_", and add a new connection to your Linux server.

# SpecC Syntax Highlighting

To enable basic SpecC syntax highlighting, associate .sc and .sh files with the C++ highlighter. For this open the Menu: _Settings_ -> _Style Configurator ..._. Under _Language_ select C++ and add into the "_User ext.:_" text box the value "sc sh". To enable detection of additional SpecC keywords, select the following _Style:_ and add to be box on the bottom right "user-defined keywords":

<table style="width: 355px; height: 80px;" cellspacing="1" cellpadding="1" border="1">

|Style|User-defined Keywords|
|---|---|
|TYPE WORD|behavior channel interface implements signal bit in out inout piped note|
|INSTRUCTION WORD|wait notify waitfor par fsm pipe interrupt trap|
