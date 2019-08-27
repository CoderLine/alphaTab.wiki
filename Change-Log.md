Here you find all the changes of alphaTab over time. As this page is quite fresh, not the whole past history is yet covered. 

# 2019-08-27

## [Improvement] Reference API Documentation added 
Related PR: [#262](https://github.com/CoderLine/alphaTab/pull/262)

Related issue: [#154](https://github.com/CoderLine/alphaTab/issues/154)

## [Improvement] New Audio Synthesis Engine (TinySoundFont) added
Related PR: [#261](https://github.com/CoderLine/alphaTab/pull/261)

Related issues: [#123](https://github.com/CoderLine/alphaTab/issues/123), [#244](https://github.com/CoderLine/alphaTab/issues/244), [#236](https://github.com/CoderLine/alphaTab/issues/236)



# 2019-07-28

## [Bug/Improvement] Adjusted player cursor behavior on pause/play situations
Related issue: [#255](https://github.com/CoderLine/alphaTab/issues/255)

# 2019-05-30

## [Feature] Add support for sections in alphaTex
Related issue: [#245](https://github.com/CoderLine/alphaTab/issues/245)

# 2019-04-13

## [Feature] Add support for anacrusis
Related issue: [#247](https://github.com/CoderLine/alphaTab/issues/247)


# 2019-02-17

## [Bug] Wrong duplicate triplet feel indicators
Related issue: [#238](https://github.com/CoderLine/alphaTab/issues/238)
## [Bug] Ensure triplet feel is not only single bar in alphaTex
Related issue: [#239](https://github.com/CoderLine/alphaTab/issues/239)

# 2019-02-16

## [Feature] Tapping effect for alphaTex
Related issue: [#225](https://github.com/CoderLine/alphaTab/issues/225)
## [Feature] Triplet feel for alphaTex
Related issue: [#230](https://github.com/CoderLine/alphaTab/issues/230)
## [Bug] AlphaTab does not intercept all click events anymore. 
Related issue: [#231](https://github.com/CoderLine/alphaTab/issues/231)
## [Bug] Ensure tuplet is not overwritten 
Related issue: [#233](https://github.com/CoderLine/alphaTab/issues/233)
## [Bug] Ensure correct loglevel forwarding to worker 
Related issue: [#235](https://github.com/CoderLine/alphaTab/issues/235)


# 2019-01-20

## [Improvement] Beams are placed on full tuplet groups over classical time-grouping
Related issue: [#222](https://github.com/CoderLine/alphaTab/issues/222)
## [Feature] Support for all slide types to alphaTex
Related issue: [#223](https://github.com/CoderLine/alphaTab/issues/223)
## [Bug] Chord diagram information caused cyclic references on serialization
Related issue: [#224](https://github.com/CoderLine/alphaTab/issues/224)

# 2018-12-24

## [Maintenance] Unified API for alphaTab across platforms and updated .net controls accordingly
Related issue [#219](https://github.com/CoderLine/alphaTab/issues/219)
## [Feature] Ensure all features of the JavaScript version are available in the .net version too (player, resizing etc.) by using the unified logic 
Related issue: [#132](https://github.com/CoderLine/alphaTab/issues/132)


# 2018-12-21

## [Feature] Added settings to adjust fonts and colors that are used for rendering
Related Issue: [#215](https://github.com/CoderLine/alphaTab/issues/215)

## [Maintenance] NuGet dependencies updated, .net Framework upgraded to 4.7.2, Xamarin Android updated to 8.1

# 2018-11-17

## [Feature] Add tied note support to non-stringed instruments (inkl. alphaTex)
Related Issue: [#206](https://github.com/CoderLine/alphaTab/issues/206)

# 2018-11-04

## [Feature] Added 'all' placeholder for tracks option to support multi-track alphaTex better. 
Related Issue: [#207](https://github.com/CoderLine/alphaTab/issues/207)

## [Feature] Added multiple tracks and staves support to alphaTex. 
Related Issue: [#207](https://github.com/CoderLine/alphaTab/issues/207)

# 2018-10-11

## [Bug] Tied notes not working in alphaTex
Related Issue: [#203](https://github.com/CoderLine/alphaTab/issues/203)


# 2018-10-07
## [Feature] Chord Diagrams
Related Issue: [#203](https://github.com/CoderLine/alphaTab/issues/203)

AlphaTab shows now chord diagrams by default. For Guitar Pro 6 and 7 files the settings for displaying them are considered.

https://docs.alphatab.net/develop/features/effects#chords

## [Feature] Chords in AlphaTex
Related Issue: [#203](https://github.com/CoderLine/alphaTab/issues/203)

In AlphaTex users can now define chords. 

https://docs.alphatab.net/develop/alphatex/beat-effects#chords

# 2018-09-29

## [Feature] Stave configurations as defined in GP are now read by AlphaTab
Related Issue: [#199](https://github.com/CoderLine/alphaTab/issues/199)

AlphaTab considers now which staves are enabled in Guitar Pro for a track. Supported are tabs, standard notation and grand-staff. Not supported is slash notation. 

## [Bug] Audio Context needs to be started (auto-play prevention by browsers)
Related Issue: [#200](https://github.com/CoderLine/alphaTab/issues/200)

Many browsers do not allow auto-play on HTML5 Audio Context. This can lead to the audio playback not working. AlphaTab tries to resume the audio context accordingly. 

## [Bug] Grace Notes not properly rendered in default display mode.
Related Issue: [#202](https://github.com/CoderLine/alphaTab/issues/202)

## [Bug] Grace note order was reversed if multiple grace notes are directly following each other.
Related Issue: [#202](https://github.com/CoderLine/alphaTab/issues/202)

## [Improvement] Slurs in MusicXML are now better handled
Related Issue: [#202](https://github.com/CoderLine/alphaTab/issues/202)

AlphaTab tries to use the start and end note of the for slurs and ties as it is specified in the MusicXML file. 

# 2018-09-09

## [Bug] Rests Beats did not show any symbol. 
Related Issue: [#198](https://github.com/CoderLine/alphaTab/issues/198)

## [Bug] PreBend-Release bends audio was not generated correctly for songbook bends. 

## [Feature] Duration of songbook whammy dips can now be specified. 
A new setting was added which allows to specify how long a songbook whamym dip should take in milliseconds: 

- Setting: `Settings.SongBookDipDuration = 250` (default: 250ms) 
- Json Setting: `{ "songBookDipDuration: 250 }`
- Data Annotation: `data-song-book-dip-duration="250"`

## [Bug] Bends should continue into next beat if the note is tied. 
## [Bug] Gradual Bends were not correctly generated for songbook mode.  
## [Bug] Prevent deep whammy dives to exceed allowed midi range.  

# 2018-08-19

## [Improvement] Added JsonConversion function that correctly handle string serialization for typed arrays.  
## [Improvement] Better Node.js support via enhanced "browser" feature detection.  

# 2018-08-13
## [Improvement] Enhanced "silent seek" for playback to overcome "cracking/clicking" noices on repeats.  


# 2018-07-28

## [Improvement] Enhanced display and playback of grace notes. 
## [Feature] Added setting to set fixed playback duration of bends and whammys for songbook mode. 

- Setting: `Settings.SongBookBendDuration= 75` (default: 75ms) 
- Json Setting: `{ "songBookBendDuration: 75}`
- Data Annotation: `data-song-book-bend-duration="75"`

## [Bug] Rendering failed if slides without target note was contained in file. 
Related Issue: [#185](https://github.com/CoderLine/alphaTab/issues/185)

## [Bug] Font load detection was incomplete (HTML5 canvas rendering started before font was available). 
Related Issue: [#179](https://github.com/CoderLine/alphaTab/issues/179)

# 2018-06-27

## [Improvement] Better slur rendering which considers the distance between notes
## [Feature] Let-Ring is now treated special in songbook mode 
## [Improvement] Staff lines are again shown with a light gray which makes the overall notation look a lot cleaner (like Guitar Pro)



# 2018-06-13

## [Improvement] Better URL generation to support local file scenarios.  


# 2018-06-18

## [Feature] Added rendering of arpeggio lines


# 2018-06-10

## [Feature] Added support for Fermata display


# 2018-06-09

## [Improvement] Improved display and playback of harmonics to match Guitar Pro behavior 

# 2018-06-07

## [Feature] New SongBook display mode added
This display mode ensures some special display of the music notation that is closer to what is used in traditional Song Books. This especially focuses on the display/playback of whammys and bends. 
This feature overall enhances how whammys and bends are displayed in alphaTab (also in the Guitar Pro display mode). 

Guitar Pro follows some different display practices that are not always common in music theory. 

- Setting: `Settings.DisplayMode = "songbook"` (default: "guitarpro") 
- Json Setting: `{ "displayMode: "songbook" }`
- Data Annotation: `data-display-mode="songbook"`

