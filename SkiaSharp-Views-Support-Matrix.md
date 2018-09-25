
<table>
  <tr>
    <th></th>
    <th colspan="2">CPU / Raster</th>
    <th colspan="2">GPU / Accelerated</th>
  </tr>
  <tr>
    <th></th>
    <th>Native</th>
    <th>Xamarin.Forms</th>
    <th>Native</th>
    <th>Xamarin.Forms</th>
  </tr>
  <tr>
    <td align="right"><b>Android</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKCanvasView</code><br/><code>SKSurfaceView</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKGLTextureView</code><em>(1)</em><br/><code>SKGLSurfaceView</code><em>(1)</em></td>
    <td align="center">✔️<br/><code>SKGLView</code><em>(1)</em></td>
  </tr>
  <tr>
    <td align="right"><b>GTK</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKWidget</code></td>
    <td align="center">🔜<br/><em>(coming soon)</em></td>
    <!-- GPU -->
    <td align="center">🕵️<br/><em>(under investigation)</em></td>
    <td align="center">🔜<br/><em>(coming soon)</em></td>
  </tr>
  <tr>
    <td align="right"><b>iOS</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKCanvasView</code><br/><code>SKCanvasLayer</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKGLView</code><br/><code>SKGLLayer</code></td>
    <td align="center">✔️<br/><code>SKGLView</code><em>(1)</em></td>
  </tr>
  <tr>
    <td align="right"><b>macOS</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKCanvasView</code>️<br/><code>SKCanvasLayer</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKGLView</code><br/><code>SKGLLayer</code></td>
    <td align="center">✔️<br/><code>SKGLView</code><em>(1)</em></td>
  </tr>
  <tr>
    <td align="right"><b>Tizen</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKCanvasView</code><em>(1)</em></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKGLSurfaceView</code><em>(1)</em></td>
    <td align="center">✔️<br/><code>SKGLView</code><em>(1)</em></td>
  </tr>
  <tr>
    <td align="right"><b>tvOS</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKCanvasView</code><br/><code>SKCanvasLayer</code></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKGLView</code><br/><code>SKGLLayer</code></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
  </tr>
  <tr>
    <td align="right"><b>UWP</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKXamlCanvas</code></td>
    <td align="center">✔️<br/><code>SKCanvasView</code></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKSwapChainPanel</code></td>
    <td align="center">✔️<br/><code>SKGLView</code></td>
  </tr>
  <tr>
    <td align="right"><b>watchOS</b></td>
    <!-- CPU -->
    <td align="center">🕵️<br/><em>(under investigation)</em></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
    <!-- GPU -->
    <td align="center">🕵️<br/><em>(under investigation)</em></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
  </tr>
  <tr>
    <td align="right"><b>WinForms</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKControl</code></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
    <!-- GPU -->
    <td align="center">✔️<br/><code>SKGLControl</code></td>
    <td align="center">❌<br/><em>(not supported by Xamarin.Forms)</em></td>
  </tr>
  <tr>
    <td align="right"><b>WPF</b></td>
    <!-- CPU -->
    <td align="center">✔️<br/><code>SKElement</code></td>
    <td align="center">🔜<br/><em>(coming soon)</em></td>
    <!-- GPU -->
    <td align="center">❌<br/><em>(use <code>SKGLControl</code> and <code>WindowsFormsHost</code>)</em></td>
    <td align="center">🔜<br/><em>(coming soon)</em></td>
  </tr>
</table>


## Notes

_(1)_ Supports a render loop
