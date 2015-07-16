The following experimental results are obtained on a 2.1 GHz AMD and the solving times are listed in seconds, where the timeout is set to 200 seconds. We compared with Redlog (version 3.06) and Z3 (version 4.3).

## Quantifier-free non-linear real arithmetic (QF_NRA)

### Results

<table style="width:100%;font-size:4px">
  <tr></tr>
  <tr>
    <th></th>
    <th colspan="2" align="center">rat1</th>
    <th colspan="2" align="center">rat2</th>
    <th colspan="2" align="center">rat3</th>
    <th colspan="2" align="center">rat4</th>
    <th colspan="2" align="center">redlog</th>
    <th colspan="2" align="center">Z3</th>
    <th colspan="2" align="center">Z3 parallel (2 cores)</th>
  </tr>
  <tr></tr>
  <tr>
    <th>Benchmark <p> (#examples)</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
  </tr>
  <tr><td><b>Hong</b> (20)</td>
    <td align="right">15.0%</td><td align="right">&lt;1.0</td>
    <td align="right">100.0%</td><td align="right">&lt;1.0</td>
    <td align="right">15.0%</td><td align="right">&lt;1.0</td>
    <td align="right">100.0%</td><td align="right">&lt;1.0</td>
    <td align="right">30.0%</td><td align="right">5.6</td>
    <td align="right">40.0%</td><td align="right">3.7</td>
    <td align="right">50.0%</td><td align="right">73.0</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">3</td><td align="right">&lt;1.0</td>
    <td align="right">20</td><td align="right">&lt;1.0</td>
    <td align="right">3</td><td align="right">&lt;1.0</td>
    <td align="right">20</td><td align="right">&lt;1.0</td>
    <td align="right">6</td><td align="right">5.6</td>
    <td align="right">8</td><td align="right">3.7</td>
    <td align="right">10</td><td align="right">73.0</td>
  </tr>
  <tr><td><b>Keymaera</b> (421)</td>
    <td align="right">97.6%</td><td align="right">26.0</td>
    <td align="right">96.9%</td><td align="right">17.0</td>
    <td align="right">96.4%</td><td align="right">74.7</td>
    <td align="right">98.1%</td><td align="right">25.3</td>
    <td align="right">99.5%</td><td align="right">209.3</td>
    <td align="right">99.8%</td><td align="right">11.8</td>
    <td align="right">99.8%</td><td align="right">13.8</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">411</td><td align="right">26.0</td>
    <td align="right">408</td><td align="right">17.0</td>
    <td align="right">406</td><td align="right">74.7</td>
    <td align="right">413</td><td align="right">25.3</td>
    <td align="right">419</td><td align="right">209.3</td>
    <td align="right">420</td><td align="right">11.8</td>
    <td align="right">420</td><td align="right">13.8</td>
  </tr>
  <tr><td><b>Kissing</b> (45)</td>
    <td align="right">17.8%</td><td align="right">50.2</td>
    <td align="right">35.6%</td><td align="right">375.9</td>
    <td align="right">28.9%</td><td align="right">26.5</td>
    <td align="right">28.9%</td><td align="right">54.4</td>
    <td align="right">13.3%</td><td align="right">3.3</td>
    <td align="right">68.9%</td><td align="right">1248.7</td>
    <td align="right">28.9%</td><td align="right">1155.9</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">8</td><td align="right">50.2</td>
    <td align="right">16</td><td align="right">375.9</td>
    <td align="right">13</td><td align="right">26.5</td>
    <td align="right">13</td><td align="right">54.4</td>
    <td align="right">6</td><td align="right">3.3</td>
    <td align="right">31</td><td align="right">1248.7</td>
    <td align="right">13</td><td align="right">1155.9</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">0</td><td align="right">0.0</td>
  </tr>
  <tr><td><b>Meti-Tarski</b> (7713)</td>
    <td align="right">92.7%</td><td align="right">4964.3</td>
    <td align="right">92.8%</td><td align="right">4658.3</td>
    <td align="right">93.2%</td><td align="right">3974.8</td>
    <td align="right">95.6%</td><td align="right">3109.4</td>
    <td align="right">96.6%</td><td align="right">11617.9</td>
    <td align="right">99.9%</td><td align="right">405.6</td>
    <td align="right">99.9%</td><td align="right">425.9</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">4766</td><td align="right">2180.8</td>
    <td align="right">4740</td><td align="right">2952.1</td>
    <td align="right">4802</td><td align="right">1803.8</td>
    <td align="right">4815</td><td align="right">2290.4</td>
    <td align="right">4859</td><td align="right">7128.7</td>
    <td align="right">5025</td><td align="right">140.8</td>
    <td align="right">5025</td><td align="right">189.1</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">2385</td><td align="right">2738.4</td>
    <td align="right">2418</td><td align="right">1706.2</td>
    <td align="right">2388</td><td align="right">2170.9</td>
    <td align="right">2560</td><td align="right">819.0</td>
    <td align="right">2590</td><td align="right">4489.2</td>
    <td align="right">2681</td><td align="right">264.8</td>
    <td align="right">2683</td><td align="right">236.8</td>
  </tr>
  <tr><td><b>Witness</b> (99)</td>
    <td align="right">72.7%</td><td align="right">2110.9</td>
    <td align="right">64.6%</td><td align="right">332.2</td>
    <td align="right">21.2%</td><td align="right">10.9</td>
    <td align="right">75.8%</td><td align="right">937.9</td>
    <td align="right">5.1%</td><td align="right">61.1</td>
    <td align="right">21.2%</td><td align="right">153.5</td>
    <td align="right">21.2%</td><td align="right">107.1</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">55</td><td align="right">2110.6</td>
    <td align="right">47</td><td align="right">331.9</td>
    <td align="right">4</td><td align="right">9.8</td>
    <td align="right">58</td><td align="right">937.6</td>
    <td align="right">5</td><td align="right">61.1</td>
    <td align="right">4</td><td align="right">106.0</td>
    <td align="right">4</td><td align="right">75.3</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">17</td><td align="right">&lt;1.0</td>
    <td align="right">17</td><td align="right">&lt;1.0</td>
    <td align="right">17</td><td align="right">1.1</td>
    <td align="right">17</td><td align="right">&lt;1.0</td>
    <td align="right">0</td><td align="right">0.0</td>
    <td align="right">17</td><td align="right">47.5</td>
    <td align="right">17</td><td align="right">31.8</td>
  </tr>
  <tr><td><b>Zankl</b> (166)</td>
    <td align="right">27.7%</td><td align="right">489.1</td>
    <td align="right">25.9%</td><td align="right">217.4</td>
    <td align="right">19.3%</td><td align="right">41.7</td>
    <td align="right">25.9%</td><td align="right">101.3</td>
    <td align="right">22.3%</td><td align="right">178.0</td>
    <td align="right">53.0%</td><td align="right">267.6</td>
    <td align="right">to appear</td><td align="right">-</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">28</td><td align="right">316.3</td>
    <td align="right">27</td><td align="right">216.8</td>
    <td align="right">15</td><td align="right">15.8</td>
    <td align="right">26</td><td align="right">80.4</td>
    <td align="right">27</td><td align="right">156.0</td>
    <td align="right">61</td><td align="right">266.3</td>
    <td align="right">-</td><td align="right">-</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">18</td><td align="right">172.9</td>
    <td align="right">16</td><td align="right">&lt;1.0</td>
    <td align="right">17</td><td align="right">26.0</td>
    <td align="right">17</td><td align="right">20.9</td>
    <td align="right">10</td><td align="right">22.0</td>
    <td align="right">27</td><td align="right">1.3</td>
    <td align="right">-</td><td align="right">-</td>
  </tr>
</table>

### Statistics

The following statistics give a rough estimation of the structure of each benchmark set's instances.

<table style="width:100%;font-size:4px">
  <tr></tr>
  <tr>
    <th> <p> benchmark <p> </th>
    <th align="center">average <p> total <p> degree</th>
    <th align="center">average <p> number of <p> variables</th>
    <th align="center">average <p> Boolean <p> complexity</th>
    <th align="center">maximal <p> total <p> degree</th>
    <th align="center">maximal <p> number of <p> variables</th>
    <th align="center">maximal <p> Boolean <p> complexity</th>
  </tr>
  <tr><td><b>Hong</b></td>
    <td align="right">10</td>
    <td align="right">10</td>
    <td align="right">1</td>
    <td align="right">20</td>
    <td align="right">20</td>
    <td align="right">1</td>
  </tr>
  <tr><td><b>Keymaera</b></td>
    <td align="right">2</td>
    <td align="right">9</td>
    <td align="right">5</td>
    <td align="right">12</td>
    <td align="right">54</td>
    <td align="right">252</td>
  </tr>
  <tr><td><b>Kissing</b></td>
    <td align="right">2</td>
    <td align="right">36</td>
    <td align="right">1</td>
    <td align="right">2</td>
    <td align="right">100</td>
    <td align="right">1</td>
  </tr>
  <tr><td><b>Meti-Tarski</b></td>
    <td align="right">6</td>
    <td align="right">3</td>
    <td align="right">1</td>
    <td align="right">44</td>
    <td align="right">8</td>
    <td align="right">9</td>
  </tr>
  <tr><td><b>Witness</b></td>
    <td align="right">3</td>
    <td align="right">3</td>
    <td align="right">1</td>
    <td align="right">4</td>
    <td align="right">4</td>
    <td align="right">1</td>
  </tr>
  <tr><td><b>Zankl</b></td>
    <td align="right">3</td>
    <td align="right">82</td>
    <td align="right">1</td>
    <td align="right">7</td>
    <td align="right">884</td>
    <td align="right">1</td>
  </tr>
</table>

The following table investigates in how many instances (in percent) the corresponding SMT-RAT strategy involves the CADModule (implements the cylindrical algebraic decomposition). 

<table style="width:100%;font-size:4px">
  <tr></tr>
  <tr>
    <th>benchmark</th>
    <th align="center">rat1</th>
    <th align="center">rat2</th>
  </tr>
  <tr><td><b>Hong</b> (20)</td>
    <td align="right">95.0%</td>
    <td align="right">0.0%</td>
  </tr>
  <tr><td><b>Keymaera</b> (421)</td>
    <td align="right">-</td>
    <td align="right">-</td>
  </tr>
  <tr><td><b>Kissing</b> (45)</td>
    <td align="right">2.2%</td>
    <td align="right">8.9%</td>
  </tr>
  <tr><td><b>Meti-Tarski</b> (7713)</td>
    <td align="right">25.6%</td>
    <td align="right">21.7%</td>
  </tr>
  <tr><td><b>Witness</b> (99)</td>
    <td align="right">14.1%</td>
    <td align="right">64.6%</td>
  </tr>
  <tr><td><b>Zankl</b> (166)</td>
    <td align="right">4.2%</td>
    <td align="right">9.0%</td>
  </tr>
</table>

## Quantifier-free non-linear integer arithmetic (QF_NIA)

### Results

<table style="width:100%;font-size:4px">
  <tr></tr>
  <tr>
    <th></th>
    <th colspan="2" align="center">rat1</th>
    <th colspan="2" align="center">rat2</th>
    <th colspan="2" align="center">rat3</th>
    <th colspan="2" align="center">rat4</th>
    <th colspan="2" align="center">Z3</th>
    <th colspan="2" align="center">Z3 parallel (2 cores)</th>
  </tr>
  <tr></tr>
  <tr>
    <th>benchmark <p> (#examples)</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
    <th align="center">solved <p> instances</h><th align="center">solving <p> time</th>
  </tr>
  <tr><td><b>AProve</b> (8829)</td>
    <td align="right">79.5%</td><td align="right">5077.8</td>
    <td align="right">80.3%</td><td align="right">6128.4</td>
    <td align="right">76.6%</td><td align="right">10645.0</td>
    <td align="right">80.0%</td><td align="right">3886.3</td>
    <td align="right">93.7%</td><td align="right">17142.5</td>
    <td align="right">91.0%</td><td align="right">5217.1</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">6965</td><td align="right">5038.7</td>
    <td align="right">7038</td><td align="right">5695.5</td>
    <td align="right">6698</td><td align="right">10181.3</td>
    <td align="right">7009</td><td align="right">3782.3</td>
    <td align="right">8003</td><td align="right">14603.6</td>
    <td align="right">7752</td><td align="right">4290.7</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">50</td><td align="right">39.1</td>
    <td align="right">56</td><td align="right">432.9</td>
    <td align="right">68</td><td align="right">463.6</td>
    <td align="right">58</td><td align="right">104.0</td>
    <td align="right">274</td><td align="right">2538.9</td>
    <td align="right">286</td><td align="right">926.4</td>
  </tr>
  <tr><td><b>Calypto</b> (177)</td>
    <td align="right">83.6%</td><td align="right">123.3</td>
    <td align="right">78.0%</td><td align="right">323.9</td>
    <td align="right">37.3%</td><td align="right">402.1</td>
    <td align="right">85.3%</td><td align="right">308.3</td>
    <td align="right">97.2%</td><td align="right">219.2</td>
    <td align="right">97.2%</td><td align="right">198.3</td>
  </tr><tr></tr>
  <tr><td>- sat</td>
    <td align="right">64</td><td align="right">46.5</td>
    <td align="right">59</td><td align="right">236.5</td>
    <td align="right">21</td><td align="right">304.5</td>
    <td align="right">67</td><td align="right">224.7</td>
    <td align="right">78</td><td align="right">17.8</td>
    <td align="right">79</td><td align="right">169.7</td>
  </tr><tr></tr>
  <tr><td>- unsat</td>
    <td align="right">84</td><td align="right">76.7</td>
    <td align="right">79</td><td align="right">87.4</td>
    <td align="right">45</td><td align="right">97.7</td>
    <td align="right">84</td><td align="right">83.6</td>
    <td align="right">94</td><td align="right">201.4</td>
    <td align="right">93</td><td align="right">28.6</td>
  </tr>
</table>

### Statistics

The following statistics give a rough estimation of the structure of each benchmark set's instances.

<table style="width:100%;font-size:4px">
  <tr></tr>
  <tr>
    <th> <p> benchmark <p> </th>
    <th align="center">average <p> total <p> degree</th>
    <th align="center">average <p> number of <p> variables</th>
    <th align="center">average <p> Boolean <p> complexity</th>
    <th align="center">maximal <p> total <p> degree</th>
    <th align="center">maximal <p> number of <p> variables</th>
    <th align="center">maximal <p> Boolean <p> complexity</th>
  </tr>
  <tr><td><b>AProve</b></td>
    <td align="right">2</td>
    <td align="right">14</td>
    <td align="right">1</td>
    <td align="right">15</td>
    <td align="right">985</td>
    <td align="right">1</td>
  </tr>
  <tr><td><b>Calypto</b></td>
    <td align="right">2</td>
    <td align="right">26</td>
    <td align="right">36</td>
    <td align="right">18</td>
    <td align="right">172</td>
    <td align="right">297</td>
  </tr>
</table>

The following table investigates in how many instances (in percent) the corresponding SMT-RAT strategy involves the CADModule (implements the cylindrical algebraic decomposition). 

<table style="width:100%;font-size:4px">
  <tr></tr>
  <tr>
    <th>benchmark</th>
    <th align="center">rat1</th>
    <th align="center">rat2</th>
  </tr>
  <tr><td><b>AProve</b> (8829)</td>
    <td align="right">1.3%</td>
    <td align="right">8.6%</td>
  </tr>
  <tr><td><b>Calypto</b> (177)</td>
    <td align="right">1.7%</td>
    <td align="right">0.0%</td>
  </tr>
</table>
