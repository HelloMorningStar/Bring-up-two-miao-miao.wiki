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
						<h1>Configuration help</h1>
					</div>
				</div>

				<h2>Generic</h2>

				<h3>Title</h3>
				<p>
				Name of the renderer, displayed in control
				points and other devices that support
				displaying name of the device.
				</p>

				<h3>Backend</h3>
				<p>
				Select one of the support audio output
				backends. Either <i>ALSA</i> or <i>Network
				Audio (NAA)</i>.
				</p>

				<h3>Output mode</h3>
				<p>
				Select either fixed output mode, either PCM or
				SDM, or alternatively [source] to automatically
				switch between PCM and SDM depending on source
				material.
				</p>

				<h3>Fixed volume</h3>
				<p>
				When not enabled, volume can be adjusted from
				remote control points. When set to fixed,
				volume control is not available to remote
				control points and the volume is set to
				specified fixed value.
				</p>

				<h3>Max volume</h3>
				<p>
				Sets maximum level of volume control range.
				</p>

				<h3>Min volume</h3>
				<p>
				Sets minimum level of volume control range.
				</p>

				<h3>Startup volume</h3>
				<p>
				When volume control is variable, this specifies
				the default volume setting at startup time.
				</p>

				<h3>PCM gain compensation</h3>
				<p>
				Due to nature of DSD, many DACs have different
				output levels for 0 dBFS PCM vs 0 dB DSD.
				PCM gain compensation can be used to
				compensate for this level difference.
				<table>
					<tr>
						<th>DAC type</th>
						<th>Compensation (dB)</td>
					</tr>
					<tr>
						<td>Asahi Kasei Micro (AKM)</td>
						<td>-3.5</td>
					</tr>
					<tr>
						<td>ESS Sabre</td>
						<td>0</td>
					</tr>
					<tr>
						<td>Texas Instruments /
						Burr-Brown</td>
						<td>Depends on selected AFIR,
						refer to the datasheet for
						details.</td>
					</tr>
					<tr>
						<td>Holo Audio</td>
						<td>-6</td>
					</tr>
				</p>

				<h3>Adaptive volume</h3>
				<p>
				Support for
				<a href="http://wiki.hydrogenaud.io/index.php?title=ReplayGain_2.0_specification">ReplayGain 2.0</a>
				to adjust volume offset based on loudness
				metadata. For album transport, album gain is
				used. For playlist transport, track gain is
				used. It is also important to note that some
				of the gain metadata may contain positive gain
				values, which need to be taken into account
				on the volume setting in order to avoid
				triggering limiter.
				</p>

				<p>
				<b><i>Note!</i> To leave headroom for inter-
				sample overs in reconstruction, it is not
				recommended to set volume higher than -3 dBFS.
				Pay attention to "Limits" counter on front
				page, it should stay 0 at all times!</b>
				There is no reason to go for "loudness wars"
				way and try to squeeze every last dB out of the
				DAC.
				</p>

				<h3>Channels</h3>
				<p>
				Specify number of output channels to use.
				</p>

				<h3>Options</h3>
				<p>
				<i>Auto rate family</i> switches output
				sampling rate based on source material such
				way that both source and output rate have
				a common base rate. For example 44.1 kHz or
				48 kHz.<br>
				<i>Quick pause</i> uses simple silence pattern
				for faster pause response, but increased
				likelihood of audible glitches when pause is
				toggled.<br>
				<i>Short buffer</i> uses half shorter FIFO
				buffer for audio for faster control responses,
				but increased risk of drop-outs.
				</p>
				
				<h3>Log file</h3>
				<p>
				Log output can be enabled for troubleshooting
				purposes and the location can be specified.
				</p>

				<h2>DSD sources</h2>
				<p>
				This group controls settings that may be
				relevant when source format it DSD. Depending
				on cases described below.
				</p>
				
				<h3>Direct SDM</h3>
				<p>
				When <i>Direct SDM</i> is enabled and DAC
				supports DSD input, DSD sources go through
				bit-perfect when output mode is SDM.
				When <i>Direct	SDM</i> is disabled and output
				mode is SDM, <i>Integrator</i> and
				<i>SDM-SDM Conversion</i> parameters apply.
				When output mode is PCM, <i>Gain +6 dB,
				SDM-PCM Conversion and Noise filter</i>
				parameters apply.
				<b>Note!</b> When <i>Direct SDM</i> is enabled,
				volume control is set to fixed -3.5 dB value
				also for PCM sources when output mode is set
				to SDM to avoid sudden jumps in volume at
				format changing track transition.
				</p>

				<h3>Integrator</h3>
				<p>
				Selects integrator structure type for the SDM
				remodulation loop.
				<table>
					<tr>
						<th>Integrator</th>
						<th>Description</th>
					</tr>
					<tr>
						<td>IIR</td>
						<td>Normal IIR type</td>
					</tr>
					<tr>
						<td>IIR2</td>
						<td>IIR type integrator
						structure designed to minimize
						residual noise.</td>
					</tr>
					<tr>
						<td>IIR3</td>
						<td>High order IIR type
						integrator structure.</td>
					</tr>
					<tr>
						<td>FIR</td>
						<td>Weighted FIR type</td>
					</tr>
					<tr>
						<td>FIR2</td>
						<td>Weighted FIR type
						integrator structure. 50 kHz
						audio bandwidth re DSD64.</td>
					</tr>
					<tr>
						<td>CIC</td>
						<td>Cascade comb type</td>
					</tr>
				</table>
				</p>

				<h3>SDM-SDM Conversion</h3>
				<p>
				Selects rate conversion algorithm type for
				SDM-to-SDM rate conversions. Difference between
				different algorithms is in ultrasonic frequency
				response.
				<table>
					<tr>
						<th>Rate converter</th>
						<th>Description</th>
					</tr>
					<tr>
						<td>wide</td>
						<td>Default wide bandwidth</td>
					</tr>
					<tr>
						<td>narrow</td>
						<td>Alternative medium bandwidth</td>
					</tr>
					<tr>
						<td>XFi</td>
						<td>Extreme fidelity</td>
					</tr>
				</table>
				</p>

				<h3>Gain +6 dB</h3>
				<p>
				For DSD, 0 dB reference level is defined to
				be 6 dB below 100% modulation index.
				Specification allows exceeding this reference
				level up to about +3 dB for short periods.
				This setting applies +6 dB gain for DSD sources
				bringing the typical subjective level in line
				with PCM sources. This increases possibility
				for limiting, which can be countered same way
				as for PCM by using HQPlayer's volume control.
				</p>
				
				<h3>SDM-PCM Conversion</h3>
				<p>
				Rate down-conversion algorithm used for
				SDM-to-PCM conversions. Output PCM sampling
				rate of the conversion is 1/16th of the
				original SDM rate.
				<table>
					<tr>
						<th>Conversion type</th>
						<th>Description</th>
					</tr>
					<tr>
						<td>traditional</td>
						<td>Traditional recursive
						conversion algorithm.
						Minimizes amount of ringing by
						using slow roll-off filters.</td>
					</tr>
					<tr>
						<td>single-steep</td>
						<td>Single-pass with steep
						cut-off.</td>
					</tr>
					<tr>
						<td>single-short</td>
						<td>Single-pass with normal
						cut-off. Optimized tradeoff
						between ringing and wide
						frequency response.</td>
					</tr>
					<tr>
						<td>sinc-S</td>
						<td>Adaptive length single-pass
						with very steep cut-off.
						(4096 x ratio taps)
						</td>
					</tr>
					<tr>
						<td>sinc-M</td>
						<td>Million tap single-pass
						with very steep cut-off.</td>
					</tr>
					<tr>
						<td>poly-lin</td>
						<td>Linear-phase single-pass.</td>
					</tr>
					<tr>
						<td>poly-mp</td>
						<td>Minimum-phase single-pass.</td>
					</tr>
					<tr>
						<td>poly-short-lin</td>
						<td>Linear-phase slow roll-off
						single-pass.</td>
					</tr>
					<tr>
						<td>poly-short-mp</td>
						<td>Minimum-phase slow roll-off
						single-pass.</td>
					</tr>
					<tr>
						<td>poly-xtr</td>
						<td>Linear-phase extreme
						cut-off and attenuation
						single-pass.</td>
					</tr>
					<tr>
						<td>poly-xtr-short</td>
						<td>Short linear-phase
						extreme cut-off and attenuation
						single-pass.</td>
					</tr>
					<tr>
						<td>poly-ext2</td>
						<td>Linear-phase with sharp
						cut-off and very high
						attenuation single-pass.</td>
					</tr>
					<tr>
						<td>poly-gauss-long</td>
						<td>Very steep and high
						attenuation single-pass
						Gaussian.</td>
					</tr>
					<tr>
						<td>none</td>
						<td>No rate conversion.
						Mostly suitable when output
						is very high rate PCM.</td>
					</tr>
				</table>
				</p>

				<h3>Noise filter</h3>
				<p>
				Filter for removing shaped noise of DSD
				material.
				<table>
					<tr>
						<th>Noise filter</th>
						<th>Description</th>
					</tr>
					<tr>
						<td>standard</td>
						<td>Standard noise filter
						(DSD spec) will be applied.</td>
					</tr>
					<tr>
						<td>low</td>
						<td>Similar to standard, but
						has lower corner frequency and
						results in almost flat noise
						profile in ultrasonic range.</td>
					</tr>
					<tr>
						<td>high-order</td>
						<td>High order noise filter
						designed for material created
						with high order modulators.</td>
					</tr>
					<tr>
						<td>sac</td>
						<td>Moving average converter
						combined with fourth order
						IIR, simulating behavior of
						the Signalyst DSC-1 DAC.</td>
					</tr>
					<tr>
						<td>wec</td>
						<td>Weighted element converter.</td>
					</tr>
					<tr>
						<td>wec2</td>
						<td>Weighted element converter.
						Optimized to closely match
						DSD/SACD specification.</td>
					</tr>
					<tr>
						<td>slow-lin</td>
						<td>Slow roll-off linear-phase
						filter.</td>
					</tr>
					<tr>
						<td>slow-mp</td>
						<td>Slow roll-off minimum-phase
						filter.</td>
					</tr>
					<tr>
						<td>medium</td>
						<td>Medium roll-off
						linear-phase filter designed
						to be as gentle as possible
						while passing minimal amount
						of out-of-band noise.</td>
					</tr>
					<tr>
						<td>fast-lin</td>
						<td>Fast roll-off linear-phase
						filter.</td>
					</tr>
					<tr>
						<td>fast-mp</td>
						<td>Fast roll-off minimum-phase
						filter.</td>
					</tr>
					<tr>
						<td>brickwall</td>
						<td>Brickwall filter that
						doesn’t pass any out-of-band
						noise. Very steep linear phase
						filter. Cut-off at 25 kHz for
						DSD64, 50 kHz for DSD128,
						100 kHz for DSD256, 200 kHz
						for DSD512 and 400 kHz for
						DSD1024.</td>
					</tr>
				</table>
				</p>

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

				<h3>Dither</h3>
				<p>
				Dither and noise-shaper used for producing
				samples at output sample depth (word length).
				Since internal processing always happens at
				much higher resolution than output allows,
				resolution needs to be limited to the actual
				output format in a proper way. Dithers and
				noise-shapers randomize quantization error
				(rounding or truncation) of the limited output
				resolution avoiding quantization distortion.
				<table>
					<tr>
						<th>Dither / NS</th>
						<th>Description</th>
					</tr>
					<tr>
						<td>none</td>
						<td>No noise-shaping or
						dithering, only rounding.
						Only useful for bit-perfect
						playback when filter is set to
						<i>none</i>, volume is fixed
						to 0 dBFS and no other
						processing is used.
						<i>Not recommended.</i></td>
					</tr>
					<tr>
						<td>NS1</td>
						<td>Simple first order
						noise-shaping. Sample values
						are rounded and the
						quantization error is shaped
						such way that the error energy
						is pushed to the higher
						frequencies. Suitable mostly
						for &geq; 352.8 kHz upsampling.</td>
					</tr>
					<tr>
						<td>NS4</td>
						<td>Fourth order noise-shaping.
						Similar in shape as “shaped”
						dither. Suitable for rates
						&geq; 88.2 kHz.</td>
					</tr>
					<tr>
						<td>NS5</td>
						<td>Fifth order noise-shaping.
						Fairly aggressive noise-shaping
						designed for 8x and 16x rates
						(352.8/384/705.6/768 kHz). Not
						recommended for rates &leq;
						192 kHz. (Especially good for
						BB PCM1704 DAC chip and other
						R2R DACs at those highest
						rates.)</td>
					</tr>
					<tr>
						<td>NS9</td>
						<td>Ninth order noise-shaping.
						Very aggressive noise-shaping
						designed especially for 4x
						rates (176.4/192 kHz) and
						recommended for these rates.
						(Especially good for older
						16-bit 4x rate capable
						R2R DAC chips like TDA154x
						etc.)</td>
					</tr>
					<tr>
						<td>LNS15</td>
						<td>15th order linear
						noise-shaping. Smooth noise
						shaping curve designed
						specifically for 16x rates
						(705.6/768 kHz). Can be also
						used at 8x rates.</td>
					</tr>
					<tr>
						<td>RPDF</td>
						<td>Rectangular Probability
						Density Function. White noise
						dither. Computationally light
						weight, but only suitable for
						24-bit or higher output
						hardware.</td>
					</tr>
					<tr>
						<td>TPDF</td>
						<td>Triangular Probability
						Density Function. This is the
						industry standard simple dither
						mechanism. Suitable for any
						rate and recommended if
						playback rate is 44.1/48 kHz.
						<i>Recommended for general
						purpose use.</i></td>
					</tr>
					<tr>
						<td>Gauss1</td>
						<td>Gaussian Probability
						Density Function. High quality
						flat frequency dither
						recommended for rates at or
						below 96 kHz where
						noise-shaping is not suitable.</td>
					</tr>
					<tr>
						<td>shaped</td>
						<td>Shaped dither. Noise used
						in this dither has shaped
						frequency distribution to lower
						audibility of the dither noise.
						Suitable for playback rates
						&geq; 88.2 kHz.</td>
					</tr>
				</table>
				</p>

				<h3>Sample rate</h3>
				<p>
				Fixed output sample rate to use, can be used
				to lock output to a single optimal sampling
				rate. When set to <i>Auto</i>, output rate
				is highest allowed by DAC capabilities,
				<i>Rate limit</i> setting and capabilities of
				the selected filter.
				</p>

				<h3>Rate limit</h3>
				<p>
				Default preferred output rate and maximum
				rate for automatic selection.
				</p>

				<h2>SDM settings</h2>
				<p>
				These settings apply only to SDM output mode.
				</p>

				<h3>1x Oversampling</h3>
				<p>
				Oversampling filter applied for PCM sources
				when the source sampling rate is &leq; 50 kHz,
				so called "1x rate".
				</p>

				<h3>Nx Oversampling</h3>
				<p>
				Oversampling filter applied for PCM sources
				when the source sampling rate is &gt; 50 kHz,
				so called "2x rate" and higher.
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
						<td>poly-sinc-lp<br>
						<i>better space</i></td>
						<td>Linear phase polyphase sinc
						filter. Very high quality
						linear phase resampling filter,
						can perform most of the typical
						conversion ratios. Good phase
						response, but has some amount
						of pre-echo. See “FIR” PCM
						filter for further details.</td>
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
						“minphaseFIR” PCM filter for
						further	details.</td>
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
						<td>Integer</td>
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
						(non-halfband). Processing is
						two stages with minimum
						factor of 16 before applying
						special second stage. If
						difference between source and
						output rates is less than 32x,
						operates as a single stage
						with only the first stage.</td>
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
						<td>poly-sinc-mqa-lp</td>
						<td>Linear phase polyphase sinc
						filter. At 1x source rates
						optimized for playing MQA
						encoded content without
						decoding in order to clean up
						high frequency noise added by
						the MQA encoding. At Nx source
						rates suitable for rendering
						decoded MQA content and
						upsampling 88.2 kHz or higher
						source sampling rate,
						especially for hires PCM
						recordings of 176.4 kHz or
						higher sampling	rate. Very
						short ringing.</td>
						<td>Transients</td>
						<td>Classical, jazz, blues</td>
						<td>Any</td>
						<td>Y</td>
					</tr>
					<tr>
						<td>poly-sinc-mqa-mp</td>
						<td>Minimum phase variant of
						poly-sinc-mqa.</td>
						<td>Transients</td>
						<td>Pop, rock</td>
						<td>Any</td>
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
						sinc filter. Optimal
						time-frequency response.</td>
						<td>Transients</td>
						<td>Electronic, jazz, blues,
						pop, rock</td>
						<td>Integer</td>
						<td>N</td>
					</tr>
					<tr>
						<td>poly-sinc-gauss</td>
						<td>Gaussian polyphase
						sinc filter. Optimal
						time-frequency response.</td>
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
						<td>poly-sinc-*-2s</td>
						<td>Two stage oversampling.
						First stage rate conversion is
						performed by at least by factor
						of 8 using the selected
						algorithm. And further
						converted to the final rate
						using algorithm optimized for
						conversion of content that has
						already been processed to at
						least 8x the source rate. If
						difference between source and
						output rates is less than 16x,
						operates as single stage with
						only the first stage. This
						lowers the overall CPU load,
						while preserving the same
						conversion quality. Especially
						useful for highest output
						rates.</td>
						<td></td>
						<td></td>
						<td>Any</td>
						<td></td>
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
						<td>Integer</td>
						<td>N</td>
					</tr>
					<tr>
						<td>minringFIR-mp</td>
						<td>Minimum phase variant of
						minringFIR.</td>
						<td>Transients</td>
						<td></td>
						<td>Integer</td>
						<td>N</td>
					</tr>
					<tr>
						<td>closed-form</td>
						<td>Closed form interpolation
						with high number of taps.</td>
						<td></td>
						<td></td>
						<td>2<sup>x</sup></td>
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
						<td>2<sup>x</sup></td>
						<td>N</td>
					</tr>
					<tr>
						<td>closed-form-16M</td>
						<td>Closed form interpolation
						with 16 million taps.</td>
						<td></td>
						<td></td>
						<td>2<sup>x</sup></td>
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
						with 4 million taps at DSD64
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

				<h3>Modulator</h3>
				<p>
				Noise-shaping modulator to produce high rate
				output bit streams.
				<table>
					<tr>
						<th>Modulator</th>
						<th>Description</th>
					</tr>
					<tr>
						<td>DSD5</td>
						<td>Rate adaptive fifth order
						one-bit delta-sigma modulator.</td>
					</tr>
					<tr>
						<td>DSD5EC</td>
						<td>Rate adaptive fifth order
						one-bit delta-sigma modulator
						with extended compensation.</td>
					</tr>
					<tr>
						<td>DSD5v2</td>
						<td>Revised fifth order fixed
						configuration one-bit
						delta-sigma modulator.</td>
					</tr>
					<tr>
						<td>ASDM5</td>
						<td>Adaptive fifth order
						one-bit delta-sigma modulator.</td>
					</tr>
					<tr>
						<td>ASDM5EC</td>
						<td>Adaptive fifth order
						one-bit delta-sigma modulator
						with extended compensation.</td>
					</tr>
					<tr>
						<td>ASDM5ECv2</td>
						<td>Second generation of ASDM5EC
						with minor improvements.</td>
					</tr>
					<tr>
						<td>DSD7</td>
						<td>Seventh order fixed
						configuration one-bit
						delta-sigma modulator.</td>
					</tr>
					<tr>
						<td>ASDM7</td>
						<td>Adaptive seventh order
						one-bit delta-sigma modulator.</td>
					</tr>
					<tr>
						<td>ASDM7EC</td>
						<td>Adaptive seventh order
						one-bit delta-sigma modulator
						with extended compensation.</td>
					</tr>
					<tr>
						<td>ASDM7ECv2</td>
						<td>Second generation of ASDM7EC
						with minor improvements.</td>
					</tr>
					<tr>
						<td>DSD5v2 256+fs</td>
						<td>Revised fifth order one-bit
						delta-sigma modulator optimized
						for rates &geq; 10 MHz.</td>
					</tr>
					<tr>
						<td>DSD7 256+fs</td>
						<td>Seventh order one-bit
						delta-sigma modulator optimized
						for rates &geq; 10 MHz.</td>
					</tr>
					<tr>
						<td>AMSDM7 512+fs</td>
						<td>Special adaptive seventh
						order “pseudo-multi-bit”
						modulator optimized for rates
						&geq; 20 MHz.</td>
					</tr>
					<tr>
						<td>AMSDM7EC 512+fs</td>
						<td>Special adaptive seventh
						order “pseudo-multi-bit”
						modulator with extended
						compensation optimized for
						rates &geq; 20 MHz.</td>
					</tr>
				</table>
				</p>

				<h3>Bit rate</h3>
				<p>
				Fixed output bit rate to use, can be used
				to lock output to a single optimal bit rate.
				When set to <i>Auto</i>, output rate is
				highest allowed by DAC capabilities,
				<i>Rate limit</i> setting and capabilities of
				the selected filter.
				</p>

				<h3>Rate limit</h3>
				<p>
				Default preferred output rate and maximum
				rate for automatic selection.
				</p>

				<h2>ALSA backend</h2>
				<p>
				Settings for locally connected audio devices.
				</p>

				<h3>Device</h3>
				<p>
				Output device selection. Currently active
				device is shown as "<i>Current</i>" since it is
				in use at the moment. Other devices that are
				not busy/reserved are shown on the list.
				</p>

				<h3>Channel offset</h3>
				<p>
				For multichannel devices that expose for
				example multiple stereo pairs, or have separate
				channels for different types of output (eg.
				analog and S/PDIF), offset for the channels
				to be used is set here. For example if a device
				has 8 output channels (4 stereo pairs),	number
				channels is set to 2 and output is wanted on
				channels 3 and 4, offset is set to 2.
				</p>

				<h3>DAC bits</h3>
				<p>
				Many audio devices claim different PCM word
				length than the actual D/A conversion has.
				For example S/PDIF interface could claim to
				have 32 bits while only 24 bits can be
				actually transmitted over S/PDIF. And a DAC
				at the other end of S/PDIF could be R2R
				design having only 16 bit word length. Since
				for example S/PDIF is unidirectional, it is
				not possible to obtain information about the
				connected DAC. For this reason it is important
				to set the actual number of bits to be used
				here. This defines dither / noise-shaping depth
				for the output. Setting value to <i>0</i> means
				the word length claimed by audio device should
				be used.
				</p>

				<h3>Buffer time</h3>
				<p>
				Size of the device driver audio buffer in
				milliseconds. 100 ms is good starting point
				for the value and there is rarely need to
				change this. Setting value to <i>0</i> means
				default buffer size.
				</p>

				<h3>DoP</h3>
				<p>
				For DSD capable devices that are not supported
				for native raw DSD transfer, usually support
				DoP method where DSD data is packed into
				regular looking PCM samples with special marker
				bytes the DAC recognizes and knows how to
				decode the data. Do not enable this setting
				if you are not sure your DAC supports DoP.
				If it is enabled for devices that do not
				support it, quiet hiss can be heard during
				playback.
				</p>

				<h3>48k DSD</h3>
				<p>
				Most DACs that support DSD, only support DSD at
				multiples of 44.1k base sampling rate. However
				they still likely announce support also for
				48k base DSD sampling rates. This setting
				enables these rates, only set it if you are
				sure that your DAC actually supports DSD also
				at 48k base rates.
				</p>

				<h2>Network Audio backend</h2>
				<p>
				Settings for Network Audio Adapters (NAA).
				</p>

				<h3>Device</h3>
				<p>
				Output device selection. Currently active
				device is shown as "<i>Current</i>" since it is
				in use at the moment. Other devices that are
				not busy/reserved are shown on the list.
				List shows all free audio devices found in
				NAA's found to be available on the network.
				List items combine name of the NAA and audio
				device behind it, separated by a colon.
				</p>

				<h3>DAC bits</h3>
				<p>
				Many audio devices claim different PCM word
				length than the actual D/A conversion has.
				For example S/PDIF interface could claim to
				have 32 bits while only 24 bits can be
				actually transmitted over S/PDIF. And a DAC
				at the other end of S/PDIF could be R2R
				design having only 16 bit word length. Since
				for example S/PDIF is unidirectional, it is
				not possible to obtain information about the
				connected DAC. For this reason it is important
				to set the actual number of bits to be used
				here. This defines dither / noise-shaping depth
				for the output. Setting value to <i>0</i> means
				the word length claimed by audio device should
				be used.
				</p>

				<h3>Buffer time</h3>
				<p>
				Size of the device driver audio buffer in
				milliseconds. Setting value to <i>0</i> means
				default buffer size. Always use default
				buffer size, unless you have a strong reason
				to do otherwise.
				</p>

				<h3>DoP</h3>
				<p>
				For DSD capable devices that are not supported
				for native raw DSD transfer, usually support
				DoP method where DSD data is packed into
				regular looking PCM samples with special marker
				bytes the DAC recognizes and knows how to
				decode the data. Do not enable this setting
				if you are not sure your DAC supports DoP.
				If it is enabled for devices that do not
				support it, quiet hiss can be heard during
				playback.
				</p>

				<h3>48k DSD</h3>
				<p>
				Most DACs that support DSD, only support DSD at
				multiples of 44.1k base sampling rate. However
				they still likely announce support also for
				48k base DSD sampling rates. This setting
				enables these rates, only set it if you are
				sure that your DAC actually supports DSD also
				at 48k base rates.
				</p>

				<h3>IPv6</h3>
				<p>
				Enable/disable IPv6 support. In most cases can
				be safely left enabled. When IPv6 support is
				enabled, devices having only IPv4 connectivity
				can be still found and used. When IPv6 support
				is enabled, network is used in dual stack mode
				with support for both IPv4 and IPv6
				simultaneously. NAA discovery usually works
				more reliably when IPv6 support is enabled.
				IPv6 supports auto-configuration for local
				networks.
				</p>
			</div>
		</div>
		<div class="clear">
			<span></span>
		</div>
		<div class="footer">
			Copyright (C) 2018-2021 Jussi Laako / Signalyst.
			All rights reserved.
		</div>
	</body>
</html>


</pre>