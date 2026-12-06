<h2 data-heading="On the new computer">On the new computer</h2>
<p><strong>4. Install the tools:</strong> Git, Rust (<a href="https://rustup.rs" class="external-link" target="_blank" rel="noopener nofollow">https://rustup.rs</a>), Node.js 20 or newer, and uv:</p>
<pre><code>cd ~ &#x26;&#x26; curl -LsSf https://astral.sh/uv/install.sh | sh
</code></pre>
<p><strong>5. Get the code.</strong> Clone it into the same folder as on this computer so the commands below work unchanged. If you use a different folder, change the paths in every command.</p>
<pre><code>cd ~/Documents &#x26;&#x26; mkdir -p "My Projects/Hardware Hackathon" &#x26;&#x26; cd "My Projects/Hardware Hackathon" &#x26;&#x26; git clone https://github.com/hudmarc/norma-core.git &#x26;&#x26; cd norma-core &#x26;&#x26; git checkout robot-pick
</code></pre>
<p><strong>6. Put the copied folders back</strong> at the same paths:</p>
<ul>
<li><code>station_data</code> goes into <code>norma-core/software/station/bin/station/</code></li>
<li><code>models</code> goes into <code>norma-core/software/station/examples/robot-pick/</code></li>
</ul>
<p><strong>7. Build the viewer, then the station.</strong> The station includes the viewer inside it, so build the viewer first.</p>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core/software/station/clients/station-viewer" &#x26;&#x26; npm ci &#x26;&#x26; npm run build
</code></pre>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core" &#x26;&#x26; cargo build --release -p station
</code></pre>
<p><strong>8. Install the Python parts:</strong></p>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/elrobot-ik-api" &#x26;&#x26; uv sync
</code></pre>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" &#x26;&#x26; uv sync
</code></pre>
<p>If you skipped copying <code>models</code>, the download commands for the depth model are at the top of <code>robot_pick/perception/depth.py</code>. YOLO-World downloads itself the first time it runs.</p>
<h2 data-heading="Start it, in this order, each in its own terminal">Start it, in this order, each in its own terminal</h2>
<p><strong>9. Plug in the arm</strong> (12 V power on, USB in) and both cameras.</p>
<p><strong>10. Station</strong>, which must be run from its own folder so it finds <code>station_data</code>:</p>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core/software/station/bin/station" &#x26;&#x26; ../../../../target/release/station
</code></pre>
<p><strong>11. Arm API:</strong></p>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/elrobot-ik-api" &#x26;&#x26; STATION_URL=ws://localhost:8889/api IK_PORT=8020 uv run elrobot-ik
</code></pre>
<h2 data-heading="Check it before moving anything">Check it before moving anything</h2>
<p><strong>12. Health check.</strong> It should report the station, the arm (calibrated), both cameras and torch as OK:</p>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" &#x26;&#x26; uv run robot-pick doctor
</code></pre>
<p>If it says the arm is <strong>not calibrated</strong>, <code>station_data</code> isn't in the right place.</p>
<p><strong>13. Motors.</strong> Every motor should show about 12 V and no error:</p>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" &#x26;&#x26; uv run robot-pick arm-status
</code></pre>
<p><strong>14. Cameras.</strong> The new computer may number the two cameras the other way round. Take one look:</p>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" &#x26;&#x26; uv run robot-pick observe
</code></pre>
<p>Then open <code>data/anaglyph_last.jpg</code>:</p>
<ul>
<li>Blue and red copies sitting side by side on the same rows means the cameras are right.</li>
<li>Copies offset up and down or badly misaligned usually means left and right are swapped. Swap <code>cameras.left.index</code> and <code>cameras.right.index</code> in <code>config.yaml</code> and look again.</li>
</ul>
<p><strong>15. First real move.</strong> Type <code>go</code> when it asks:</p>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" &#x26;&#x26; uv run robot-pick arm-goto home --real
</code></pre>
<p><strong>16. Picker and browser:</strong></p>
<pre><code>cd "$HOME/Documents/My Projects/Hardware Hackathon/norma-core/software/station/examples/robot-pick" &#x26;&#x26; uv run robot-pick serve --real
</code></pre>
<p>Then open http://localhost:8889/robot-pick and confirm each move by typing <code>go</code> in that terminal.</p>
<h2 data-heading="Only if you moved the cameras or replaced the arm">Only if you moved the cameras or replaced the arm</h2>
<p>The camera calibration (<code>calib/stereo.npz</code>, <code>calib/hand_eye.npz</code>) comes with the code. It is only valid if the cameras are still mounted exactly as they were. If they moved, redo the calibration (<code>calib-capture</code> → <code>calib-solve</code> → <code>hand-eye-capture</code> → <code>hand-eye-solve</code>). If it's a different arm, <code>arm_api.arm_id</code> in <code>config.yaml</code> must be changed to the new arm's serial, shown by <code>arm-status</code>.</p>