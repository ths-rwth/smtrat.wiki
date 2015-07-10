The following experimental results are obtained on a 2.1 GHz AMD and the solving times are listed in seconds, where the timeout is set to 200 seconds. We compared with z3 (version 4.3).

### Quantifier-free non-linear real arithmetic (QF_NRA)

<table style="width:100%;font-size:4px">
  <tr></tr>
  <tr>
    <th></th>
    <th colspan="2" align="center">SMT-RAT</th>
    <th colspan="2" align="center">z3</th>
  </tr>
  <tr></tr>
  <tr>
    <th>Benchmark <p> (#examples)</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
  </tr>
  <tr><td><b>Hong</b> (20)</td>
    <td align="right">100.0%</td><td align="right">&lt;1.0</td>
    <td align="right">40.0%</td><td align="right">5.6</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">20</td><td align="right">&lt;1.0</td>
    <td align="right">8</td><td align="right">5.6</td>
  </tr>
  <tr><td><b>Keymaera</b> (421)</td>
    <td align="right">96.9%</td><td align="right">17.0</td>
    <td align="right">99.8%</td><td align="right">11.8</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">408</td><td align="right">17.0</td>
    <td align="right">420</td><td align="right">11.8</td>
  </tr>
  <tr><td><b>Kissing</b> (45)</td>
    <td align="right">35.6%</td><td align="right">375.9</td>
    <td align="right">68.9%</td><td align="right">1248.7</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">16</td><td align="right">375.9</td>
    <td align="right">31</td><td align="right">1248.7</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
  </tr>
  <tr><td><b>Meti-Tarski</b> (7713)</td>
    <td align="right">92.8%</td><td align="right">4658.3</td>
    <td align="right">99.9%</td><td align="right">405.6</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">4740</td><td align="right">2952.1</td>
    <td align="right">5025</td><td align="right">140.8</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">2418</td><td align="right">1706.2</td>
    <td align="right">2681</td><td align="right">264.8</td>
  </tr>
  <tr><td><b>Witness</b> (99)</td>
    <td align="right">64.6%</td><td align="right">332.2</td>
    <td align="right">21.2%</td><td align="right">153.5</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">47</td><td align="right">331.9</td>
    <td align="right">4</td><td align="right">106.0</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">17</td><td align="right">&lt;1.0</td>
    <td align="right">17</td><td align="right">47.5</td>
  </tr>
  <tr><td><b>Zankl</b> (166)</td>
    <td align="right">25.9%</td><td align="right">217.4</td>
    <td align="right">53.0%</td><td align="right">267.6</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">27</td><td align="right">216.8</td>
    <td align="right">61</td><td align="right">266.3</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">16</td><td align="right">&lt;1.0</td>
    <td align="right">27</td><td align="right">1.3</td>
  </tr>
</table>

### Quantifier-free non-linear integer arithmetic (QF_NIA)

<table style="width:100%;font-size:4px">
  <tr></tr>
  <tr>
    <th></th>
    <th colspan="2" align="center">SMT-RAT</th>
    <th colspan="2" align="center">z3</th>
  </tr>
  <tr></tr>
  <tr>
    <th>Benchmark <p> (#examples)</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
  </tr>
  <tr><td><b>AProve</b> (8829)</td>
    <td align="right">80.3%</td><td align="right">6128.4</td>
    <td align="right">93.7%</td><td align="right">17142.5</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">7038</td><td align="right">5695.5</td>
    <td align="right">8003</td><td align="right">14603.6</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">56</td><td align="right">432.9</td>
    <td align="right">274</td><td align="right">2538.9</td>
  </tr>
  <tr><td><b>Calypto</b> (177)</td>
    <td align="right">78.0%</td><td align="right">323.9</td>
    <td align="right">97.2%</td><td align="right">219.2</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">59</td><td align="right">236.5</td>
    <td align="right">78</td><td align="right">17.8</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">79</td><td align="right">87.4</td>
    <td align="right">94</td><td align="right">201.4</td>
  </tr>
</table>