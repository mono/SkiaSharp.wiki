
<table>
  <tr>
    <th></th>
    <th colspan="3">CPU / Raster</th>
    <th colspan="3">GPU / Accelerated</th>
  </tr>
  <tr>
    <th></th>
    <th>Memory</th>
    <th>Native View</th>
    <th>Xamarin.Forms View</th>
    <th>Memory</th>
    <th>Native View</th>
    <th>Xamarin.Forms View</th>
  </tr>
  <tr>
    <td align="center"><b>Android</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code><br/><code>SKSurfaceView</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKGLTextureView</code><br/><code>SKGLSurfaceView</code></td>
    <td align="center">✔️<br/><code>SKGLView</code></td>
  </tr>
  <tr>
    <td align="center"><b>GTK</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKWidget</code></td>
    <td align="center">🔜<br/><em>(coming soon)</em></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">🕵️<br/><em>(under investigation)</em></td>
    <td align="center">🔜<br/><em>(coming soon)</em></td>
  </tr>
  <tr>
    <td align="center"><b>iOS</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code><br/><code>SKCanvasLayer</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKGLView</code><br/><code>SKGLLayer</code></td>
    <td align="center">✔️<br/><code>SKGLView</code></td>
  </tr>
  <tr>
    <td align="center"><b>macOS</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code>️<br/><code>SKCanvasLayer</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKGLView</code><br/><code>SKGLLayer</code></td>
    <td align="center">✔️<br/><code>SKGLView</code></td>
  </tr>
  <tr>
    <td align="center"><b>Tizen</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKGLSurfaceView</code></td>
    <td align="center">✔️<br/><code>SKGLView</code></td>
  </tr>
  <tr>
    <td align="center"><b>tvOS</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code><br/><code>SKCanvasLayer</code></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKGLView</code><br/><code>SKGLLayer</code></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
  </tr>
  <tr>
    <td align="center"><b>UWP</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKXamlCanvas</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKSwapChainPanel</code></td>
    <td align="center">✔️<br/><code>SKGLView</code></td>
  </tr>
  <tr>
    <td align="center"><b>watchOS</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">🕵️<br/><em>(under investigation)</em></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">🕵️<br/><em>(under investigation)</em></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
  </tr>
  <tr>
    <td align="center"><b>Windows.Forms</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKControl</code></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKGLControl</code></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
  </tr>
  <tr>
    <td align="center"><b>WPF</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">✔️<br/><code>SKElement</code></td>
    <td align="center">🔜<br/><em>(coming soon)</em></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSurface</code></td>
    <td align="center">❌<br/><em>(use <code>SKGLControl</code> and <code>WindowsFormsHost</code>)</em></td>
    <td align="center">🔜<br/><em>(coming soon)</em></td>
  </tr>
</table>
