Welcome to the Emacs_Configuration wiki!

**Insert 4 spaces instead of tab:**
Method #1:
Set it within Emacs: Options → Customize Emacs → Top-level Customization Group → Programming → Languages → C. Here, change ‘C Basic Offset’ and save for future sessions. This will only affect buffers opened after setting, not the ones already open.


Method #2:
edit **~/.emacs** file, and add following line:

    '(setq tab-stop-list (number-sequence 4 200 4))


**show line numbers:**

    M-x linum-mode

