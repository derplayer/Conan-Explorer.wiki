This is a rough quick guide to start translating which will be improved in the future
1. Go to "File > Open"
2. Select the file type "PSX Image (*.cue/*.bin)" and select the "Meitantei Conan (Japan)" .bin or .cue file
3. When everything is finished go to the "Tools > Script Editor..."
4. Now in the Script Editor go to "File > Decompress All", this will decompress all the script files inside the SCRIPT.PKN
5. Now we need to setup the font by going to "Tools > Font Settings..." inside the Script Editor
6. Here you can now select the font that should be used, "Quarlow" font is what we use at size 12
7. Also, you need to enter all the allowed splitted symbols for you specific language for example: "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ.,-':!?()1234567890" for english
8. You can click on the "Update Preview" button to see how the font and symbols would look like ingame
9. Now close the "Font Settings"
10. For now there a some symbols that should not be overwritten (TODO list of locked symbols) for changing which symbols should be overwritten go to "Tools > Locked Characters..."
11. Now you can start selecting a .LZB file inside the Script Editor and start changing the dialogs
12. When you are done it is recommended to save via "File > Save as..." or use the "File > Save -> Format -> Compress All" option and skip to step 15
13. Now you need to format the translated so a FONT.BIN file will be generated for your translated text and all the translated text will be formated to use this generated FONT.BIN file
14. Now you need to compress the changed .LZB files by right-clicking or use the option "File > Compress All"
15. You can close the Script Editor now
16. All you have to do now is build the image, for this go to "Project > Build Modified Image"
17. And your DONE! Now you can run the image inside Conan Explorer via "Project > Run Modified Image" or use a emulator of your choosing
