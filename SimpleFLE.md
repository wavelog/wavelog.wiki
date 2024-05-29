SimpleFLE ("Simple Fast Log Entry") is a syntax-based way to log multiple QSOs with a minimum of text and effort. Originally designed by [DF3CB](https://df3cb.com/fle/), it is a great way to log QSOs you've already made. SimpleFLE is not meant to be a "live" logging feature, but if you were outside in the nature and wrote down your QSOs on a sheet of paper, it is much faster to use SimpleFLE to log these QSOs in Wavelog. 

- [QSO Table](#the-qso-table)  
- [Basic Configuration](#basic-configuration)  
- [Textare and Syntax](#textarea-and-syntax)
   - [Change band and/or mode](#change-band-andor-mode)
   - [Change date](#change-date)
   - [Add a QSO](#add-a-qso)

Due the fact, that the syntax of SimpleFLE is slightly different to the origin FLE, we created this Wiki to give an detailled explaination how things work here. 

## The QSO Table
<img width="800" alt="QSO Table" src="https://github.com/wavelog/wavelog/assets/80885850/9a6349b2-2401-4d66-8f47-7396126449dc">

Entered QSOs will be shown here. Double check all callsigns and other data before saving it to Wavelog!

***

## Basic Configuration

<img width="650" alt="Basic SimpleFLE Configuration" src="https://github.com/wavelog/wavelog/assets/80885850/28dfe168-1f12-461c-94ca-ee4b084c4bd5">

In the upper left area you define some basic information for the following QSOs. 

- QSO date  
  You can define a QSO date here if you didn't make the QSOs today. If no date is set, SFLE will use today's date.  

- Station Call/Location  
  Define a station location for the QSOs you've made.  

- Operator  
  Usually the Operator Callsign is the Callsign of the logged in user. Remember that the operator is just the basic call without any pre- or suffixes. It just describes "who" did the QSOs. The used callsign during the QSO is defined in the station location (with pre-/suffixes)

***

## Textarea and Syntax

<img width="650" alt="Simple FLE Text Area" src="https://github.com/wavelog/wavelog/assets/80885850/7d8ff258-820d-466c-84b4-d43f16400f90">

This is the place where you enter your QSOs. The syntax is based on lines and 'segments'. Some segments are required, while others are optional. The order of the segments does matter, so make sure you enter the data in the correct sequence.

### Line Operator

_Line Operator_ are used to change band, mode or date. All following QSOs will have this values.

#### Change band and/or mode
All modes which are implemented in your Wavelog Instance are supported.

```
20m ssb
17m
70cm fm
am
```

To change the frequency, use MHz and a dot as the decimal sign.
```
10.112 cw
7.145
```

#### Change date


Add a date to the last date that was set. One day for each `+` sign.
```
day +
day ++
... 
```

Another way to change the date is by typing it directly in the format YYYY-MM-DD
```
date 2024-05-21
```

### Add a QSO









*** 

Links:
- Original Project by DF3CB: [https://df3cb.com/fle/](https://df3cb.com/fle/)
- SimpleFLE written by OK2CQR: [https://github.com/ok2cqr/sfle](https://github.com/ok2cqr/sfle)