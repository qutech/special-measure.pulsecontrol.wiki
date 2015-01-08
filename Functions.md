# Functions

## AWG Control

### awgadd(groups)

Uploads one or more pulsegroups to the connected AWG.


### awgclear(groups,options)

Used to delete pulses from the AWG or clear them up.


### val = awgcntrl(cntrl, chans))

Control the AWG to start/stop, etc.


### data = awggetdata(time)

Load latest awgdata.


### awggroups(ind)

Prints a list of the pulsegroups in the awgdata struct.


### grp = awggrpind(grp)

Find group index in awgdata.pulsegroups based on provided group name.


### awglist(ind,awg)

List the waveforms present on an AWG.


### zerolen = awgload(grp, ind)

Transmit pulses from group to AWG.


### awgloaddata()

Load latest awgdata file saved by awgsavedata().


### awgnpulse(groups, npulse)

Set npulse for pulsegroups.


### awgrm(grp, ctrl)

Used to delete pulses from the AWG.


### awgsavedata()

Save awgdata in plsdata.grpdir, with name generated from date and time.


### seqind = awgseqind(pulses,rep)

Find the pulse line associated with a pulse group or pulse index.


### awgswap(name)

Swap the current active AWG with an alternative.


### awgsyncwaveforms()

Make sure the list of pulses is awgdata is consistent with the AWG.


### awgupdate(groups)

Obsolete!


### waveforms = awgwaveforms(group,awg,opts)

Give a list of waveforms that are known to be loaded.


### zerolen = awgzero(grp, ind, zerolen)

Helper function to determine if a pulse is zero.

## Pulse Databse Management

### pulse = plsdefault(pulse)

Enshures correct pulse-formating and updates the format-string pulse.format depending on the content of pulse.data.


### inds = plslist(rng, name)

Tabular representation of specified pulses.


### plsplot(pulse, dict, ctrl)

Plots pulse using plstowf() as time vs. channelA and channelB, channelA vs. channelB, time vs. markerA and markerB.


### plsreadxval()

Extracts xval from pulses inside plsdata.pulses database and collecting them in plsdata.xval.


### plsnum = plsreg(pulse, plsnum)

Adds pulse to plsdata.pulses database, while enshuring correct elements and correct order of elements.


### plssync(ctrl)

Used to save and load pulse databese plsdata, while enshuring correct path-handling.


### pulse = plstotab(pulse)

Downconverts pulses of format 'elem' to format 'tab'.


### [I Q] = plsIqFnCreate(coeff, ...)

Auxiliary function for plstotab(), to process pulse elements of type 'rfpulse'.


### pulse = plstowf(pulse, dict)

Downconverts pulses of format 'tab' to format 'wf'.


### plsdefgrp(grpdef)

Enshures correct group-formating. Saves a pulse group to the path specified in plsdata.grpdir.


### plslint(pg)

Some preliminary checks for a pulsegroups.


### grpdef = plsmakegrp(name, ctrl, ind, opts)

Processes pulse group to 'wf' format and saves to disk. Used by awgadd(). Can be controlled by a string ctrl containing swiches:

* 'plot': plot pulse group
* 'check': check if any voltage value is out of awgdata.scale bounds
* 'upload': uploads pulse group to the AWG

Changes to the pulsegroup are logged inside plslog (stored with pulse).


### plsupdate(newdef)

Updates the fields of a pulsegroup. The fields name, chan, markmap, offset, pulseind, pulses cannot be updated. Formatting of the other fields must remain the same.


### val = plsinfo(ctrl, group, ind, time)

Used to retrieve fileds of a pulsegroup at a given time or check if the provided group is stale ( previously not existing, old timestamp, ...). Variable at a given time can be reclaimed using the ctrl strings:

* 'ro': returns readout
* 'zl': returns zerolen
* 'gd': returns grpdef
* 'sl': returns seqlog

Ctrl strings not honoring time:

* 'ls': list/returns pulsegroup(s) of provided name(mask) in grpdir. E.g. 'dBz*'
* 'params': returns params
* 'pl' or 'log': returns plslog
* 'rev': prints avalible revisions of the pulse in plslog
* 'stale': returns, whether the pulse is stale or not