<pre>
<!DOCTYPE html>
<html>
	<head>
		<meta name="author"
			content="Jussi Laako"/>
		<meta name="copyright"
			content="&copy; 2018-2022 Jussi Laako / Signalyst"/>
		<meta name="viewport"
			content="width=device-width, initial-scale=1.0"/>
		<link rel="stylesheet"
			type="text/css"
			href="files/default.css"
			media="screen"/>
		<title>Signalyst HQPlayer 4 Embedded</title>
	</head>
	<body>
		<div class="container">
			<div class="content">
				<div class="header">
					<div class="title">
						
					</div>
				</div>
	

				<h2>PCM settings</h2>
				<p>
				These settings apply only to PCM output mode.
				</p>

				<h3>1x Filter</h3>
				<p>
				Rate conversion filter applied when the source
				sampling rate is &leq; 50 kHz, so called
				"1x rate".
				</p>

				<h3>Nx Filter</h3>
				<p>
				Rate conversion filter applied when the source
				sampling rate is &gt; 50 kHz, so called
				"2x rate" and higher.
				</p>

				<p>
				<table>
					<tr>
						<th>Filter</th>
						<th>Description</th>
						<th>Special focus</th>
						<th>Genre</th>
						<th>Ratio</th>
						<th>Apodizing</th>
					</tr>
					<tr>
						<td>none</td>
						<td>No sample rate conversion
						happens. Only sample depth
						(word length) is changed as
						needed.</td>
						<td></td>
						<td></td>
						<td>1:1</td>
						<td>N</td>
					</tr>
					<tr>
						<td>IIR</td>
						<td>This is analog-sounding
						filter, especially suitable for
						recordings containing strong
						transients, long post-echo is
						a side effect (not usually
						audible due to masking). A
						really steep IIR filter is
						used. This filter type is
						similar to analog filters and
						has no pre-echo, but has a long
						post-echo. Small amount of
						pass-band ripple is also
						present. IIR filter is applied
						in time-domain. This filter
						performs better when resampling
						with only factor of 2 or 3 and
						somewhat worse at factor of 4
						and higher.</td>
						<td></td>
						<td>Pop, rock, jazz, blues</td>
						<td>Integer</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>FIR</td>
						<td>Typical “oversampling”
						digital filter, generally
						suitable for most uses (slight
						pre- and post-echo), but best
						on classical music recorded in
						a real world acoustic
						environment such as concert
						hall. This is the most ordinary
						filter type, usually present in
						hardware. This filter is
						applied in time-domain. It has
						average amount of pre- and
						post-echo.</td>
						<td></td>
						<td>Classical</td>
						<td>Integer</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>asymFIR</td>
						<td>Asymmetric FIR, good for
						jazz/blues, and other music
						containing transients recorded
						in real world acoustic
						environment. Otherwise same as
						FIR, but with a shorter
						pre-echo and longer post-echo.
						Modifies phase response, but
						not as much as minimum phase
						FIR.</td>
						<td></td>
						<td>Jazz, blues</td>
						<td>Integer</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>minphaseFIR</td>
						<td>Minimum phase FIR, good for
						pop/rock/electronic music
						containing strong transients
						such as drums and percussion
						and where recording is made in
						a studio using multi-track
						equipment. No pre-echo, but
						somewhat long post-echo.</td>
						<td></td>
						<td>Pop, rock, electronic</td>
						<td>Integer</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>FFT</td>
						<td>Technically good steep
						“brickwall” filter, but might
						have some side effects
						(pre-echo) on material
						containing strong transients.
						This filter is similar to FIR,
						but it is applied in
						frequency-domain and is quite
						efficient from performance
						point of view while having
						rather long impulse response.</td>
						<td></td>
						<td>Classical</td>
						<td>2<sup>x</sup></td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-lp<br>
						<i>better space</i></td>
						<td>Linear phase polyphase sinc
						filter. Very high quality
						linear phase resampling filter,
						can perform most of the typical
						conversion ratios. Good phase
						response, but has some amount
						of pre-echo. See “FIR” for
						further details.</td>
						<td>Space</td>
						<td>Classical</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-mp<br>
						<i>better transients</i></td>
						<td>Minimum phase polyphase
						sinc filter, otherwise similar
						to poly-sinc. Altered phase
						response, but no pre-echo. See
						“minphaseFIR” for further
						details.</td>
						<td>Transients</td>
						<td>Jazz, blues</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-short-lp</td>
						<td>Otherwise similar as
						poly-sinc, but shorter pre- and
						post-echos at the expense of
						filtering quality (slower
						roll-off).</td>
						<td>Space, transients</td>
						<td>Jazz, blues, electronic</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-short-mp</td>
						<td>Minimum phase variant of
						poly-sinc-short. Otherwise
						similar to poly-sinc-mp, but
						shorter post-echo (slower
						roll-off). Most optimal
						transient reproduction.</td>
						<td>Transients</td>
						<td>Pop, rock</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-long-lp</td>
						<td>Otherwise similar as
						poly-sinc, but longer pre- and
						post-echos with improved
						filtering quality (faster
						roll-off).</td>
						<td>Space</td>
						<td>Classical</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-long-ip</td>
						<td>Intermediate phase
						version of poly-sinc-long,
						with small pre-echo and longer
						post-echo with improved
						filtering quality (faster
						roll-off).</td>
						<td>Space, transients</td>
						<td>Jazz, blues, electronic</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-long-mp</td>
						<td>Minimum phase variant of
						poly-sinc-long. Otherwise
						similar to poly-sinc-mp, but
						longer post-echo with improved
						filtering quality (faster
						roll-off).</td>
						<td>Transients</td>
						<td>Pop, rock</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-hb</td>
						<td>Linear-phase polyphase
						half-band filter with steep
						cut-off and high attenuation.</td>
						<td></td>
						<td></td>
						<td>Any</td>
						<td>N</td>
					</tr>
					<tr>
						<td>poly-sinc-ext</td>
						<td>Linear phase polyphase sinc
						filter with sharper cut-off and
						somewhat lower stop-band
						attenuation, while being
						roughly equal length to
						poly-sinc.</td>
						<td></td>
						<td></td>
						<td>Integer up</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-ext2</td>
						<td>Linear phase polyphase sinc
						filter with sharp cut-off and
						high stop-band attenuation for
						extended frequency response
						while completely cutting off by
						Nyquist frequency
						(non-halfband).</td>
						<td>Timbre</td>
						<td>Any</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-ext3</td>
						<td>Very steep 8 times longer
						version of poly-sinc-ext2.</td>
						<td>Timbre</td>
						<td>Classical</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-mqa/mp3-lp</td>
						<td>Linear phase polyphase sinc
						filter. At 1x source rates
						optimized for playing MQA
						encoded content without
						decoding, or MP3 content, in
						order to clean up high
						frequency anomalies added by
						the encoding process. At Nx
						source rates suitable for
						rendering decoded MQA content
						and upsampling 88.2 kHz or
						higher source sampling rate,
						especially for hires PCM
						recordings of 176.4 kHz or
						higher sampling rate.
						Very short ringing. Early slow
						roll-off.</td>
						<td>Transients</td>
						<td>Classical, jazz, blues</td>
						<td>Integer up</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-mqa/mp3-mp</td>
						<td>Minimum phase variant of
						poly-sinc-mqa.</td>
						<td>Transients</td>
						<td>Pop, rock</td>
						<td>Integer up</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-xtr-lp</td>
						<td>Linear phase polyphase sinc
						filter with extreme cut-off and
						attenuation.</td>
						<td>Timbre</td>
						<td>Classical</td>
						<td>Any</td>
						<td>N</td>
					</tr>
					<tr>
						<td>poly-sinc-xtr-mp</td>
						<td>Minimum phase polyphase
						sinc filter with extreme
						cut-off and attenuation.</td>
						<td>Timbre</td>
						<td>Jazz, blues</td>
						<td>Any</td>
						<td>N</td>
					</tr>
					<tr>
						<td>poly-sinc-xtr-short-lp</td>
						<td>Short linear phase
						polyphase sinc filter with
						extreme cut-off and
						attenuation.</td>
						<td>Timbre</td>
						<td>Electronic, jazz, blues,
						pop, rock</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-xtr-short-mp</td>
						<td>Short minimum phase
						polyphase sinc filter with
						extreme cut-off and
						attenuation.</td>
						<td>Timbre</td>
						<td>Pop, rock</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-gauss-short</td>
						<td>Short Gaussian polyphase
						sinc filter. Optimal time-
						frequency response.</td>
						<td>Transients</td>
						<td>Electronic, jazz, blues,
						pop, rock</td>
						<td>Integer up</td>
						<td>N</td>
					</tr>
					<tr>
						<td>poly-sinc-gauss</td>
						<td>Gaussian polyphase sinc
						filter. Optimal time-
						frequency response.</td>
						<td>Transients, timbre</td>
						<td>Any</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-gauss-long</td>
						<td>Long Gaussian polyphase
						sinc filter with extremely
						high attenuation. Optimal
						time-frequency response.</td>
						<td>Transients, timbre, space</td>
						<td>Any</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-gauss-xl</td>
						<td>Extra long Gaussian
						polyphase sinc filter with
						extremely high attenuation.
						Optimal time-frequency
						response.</td>
						<td>Transients, timbre, space</td>
						<td>Classical, jazz, blues</td>
						<td>Any</td>
						<td>N</td>
					</tr>
					<tr>
						<td>poly-sinc-gauss-xla</td>
						<td>Apodizing extra long
						Gaussian polyphase sinc filter
						with extremely high
						attenuation. Optimal time-
						frequency response.</td>
						<td>Transients, timbre, space</td>
						<td>Classical, jazz, blues</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-gauss-hires-lp</td>
						<td>Linear-phase Gaussian
						filter for HiRes content with
						extremely high attenuation.
						Optimal time-frequency
						response. Also suitable for
						playback of lossy compression
						such as MP3 or MQA.</td>
						<td>Transients, timbre, space</td>
						<td>Any</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-gauss-hires-ip</td>
						<td>Intermediate-phase Gaussian
						filter for HiRes content with
						extremely high attenuation.
						Optimal time-frequency
						response. Also suitable for
						playback of lossy compression
						such as MP3 or MQA.</td>
						<td>Transients, timbre, space</td>
						<td>Any</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-gauss-hires-mp</td>
						<td>Minimum-phase Gaussian
						filter for HiRes content with
						extremely high attenuation.
						Optimal time-frequency
						response. Also suitable for
						playback of lossy compression
						such as MP3 or MQA.</td>
						<td>Transients, timbre, space</td>
						<td>Any</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>ASRC</td>
						<td>This is a special type of
						filter, slightly similar to
						FIR, but with a possibility of
						asynchronous operation for
						conversions from any rate to
						any other (on the fly variable)
						rate. Computationally
						heavy and not recommended.</td>
						<td></td>
						<td></td>
						<td>Any</td>
						<td>N</td>
					</tr>
					<tr>
						<td>polynomial-1</td>
						<td>Polynomial interpolation.
						Most natural polynomial
						interpolation for audio. Only
						two samples of pre- and
						post-echo. Frequency response
						rolls off slowly in the top
						octave. Poor stop-band
						rejection and will thus leak
						fairly high amount of
						ultrasonic images. These type
						of filters are sometimes
						referred to as “non-ringing” by
						some manufacturers.
						<i>Not recommended.</i></td>
						<td></td>
						<td></td>
						<td>Integer up</td>
						<td>N</td>
					</tr>
					<tr>
						<td>polynomial-2</td>
						<td>Similar to polynomial-1,
						but higher stop-band rejection
						with the expense of being a
						bit less natural for audio.
						<i>Not recommended.</i></td>
						<td></td>
						<td></td>
						<td>Integer up</td>
						<td>N</td>
					</tr>
					<tr>
						<td>minringFIR-lp</td>
						<td>Minimum ringing FIR. Uses
						special algorithm to create a
						linear-phase filter that
						minimizes amount of ringing
						while providing better
						frequency-response and
						attenuation than polynomial
						interpolators. Performance and
						ringing is between polynomial
						and poly-sinc-short.</td>
						<td>Transients</td>
						<td></td>
						<td>Integer up</td>
						<td>N</td>
					</tr>
					<tr>
						<td>minringFIR-mp</td>
						<td>Minimum phase variant of
						minringFIR.</td>
						<td>Transients</td>
						<td></td>
						<td>Integer up</td>
						<td>N</td>
					</tr>
					<tr>
						<td>closed-form</td>
						<td>Closed form interpolation
						with high number of taps.</td>
						<td></td>
						<td></td>
						<td>2<sup>x</sup> up</td>
						<td>N</td>
					</tr>
					<tr>
						<td>closed-form-fast</td>
						<td>Closed form interpolation
						with lower CPU load, but also
						lower precision. Output
						precision tuned to match about
						24-bit PCM.</td>
						<td></td>
						<td></td>
						<td>2<sup>x</sup> up</td>
						<td>N</td>
					</tr>
					<tr>
						<td>closed-form-M</td>
						<td>Closed form interpolation
						with one million taps.</td>
						<td></td>
						<td></td>
						<td>2<sup>x</sup> up</td>
						<td>N</td>
					</tr>
					<tr>
						<td>sinc-S</td>
						<td><i>sinc</i>-filter with
						adaptive number of taps
						(4096 x ratio).
						Very sharp
						cut-off and high attenuation.</td>
						<td>Space, timbre</td>
						<td>Any</td>
						<td>Integer</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>sinc-M</td>
						<td><i>sinc</i>-filter with one
						million taps. Very sharp
						cut-off and high attenuation.</td>
						<td>Space, timbre</td>
						<td>Classical, jazz, blues</td>
						<td>Integer</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>sinc-Mx</td>
						<td>Constant time version of
						<i>sinc-M</i> filter. Filter
						length is constant in time,
						with million taps at 16x PCM
						output rates.</td>
						<td>Space, timbre</td>
						<td>Classical, jazz, blues</td>
						<td>Integer</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>sinc-L</td>
						<td><i>sinc</i>-filter with
						adaptive number of taps
						(131070 x conversion ratio).
						Extremely sharp cut-off but
						average attenuation.</td>
						<td></td>
						<td>Classical</td>
						<td>Integer</td>
						<td>N</td>
					</tr>
					<tr>
						<td>sinc-Ls</td>
						<td>Average attenuation
						<i>sinc</i>-filter with
						adaptive number of taps.
						(4096 x ratio)</td>
						<td></td>
						<td>Any</td>
						<td>Integer</td>
						<td>N</td>
					</tr>
					<tr>
						<td>sinc-Lm</td>
						<td>Average attenuation
						<i>sinc</i>-filter with
						adaptive number of taps.
						(16384 x ratio)</td>
						<td></td>
						<td>Classical, jazz, blues</td>
						<td>Integer</td>
						<td>N</td>
					</tr>
					<tr>
						<td>sinc-Ll</td>
						<td>Average attenuation
						<i>sinc</i>-filter with
						adaptive number of taps.
						(65536 x ratio)</td>
						<td></td>
						<td>Classical</td>
						<td>Integer</td>
						<td>N</td>
					</tr>
				</table>
				</p>

				

				
	</body>
</html>


</pre>