<!-- THE REUSABLE LOGO AND LABELS ZONE -->
<div align="right" class="cs-footer-logo">
  <!-- CloudSmoker 1 Assets -->
  <img class="v1-only" src="https://github.com/cwgstreet/cloudSmoker/blob/2bfab04b95388c7ae71c3d2b0df8cb1d8890a34b/Images/CloudSmoker1%20graphic.png?raw=true" width="200" alt="CloudSmoker1">
  
  <!-- CloudSmoker 2 Assets -->
  <img class="v2-only" src="https://github.com/cwgstreet/cloudSmoker/blob/2bfab04b95388c7ae71c3d2b0df8cb1d8890a34b/Images/CloudSmoker2%20graphic.png?raw=true" width="200" alt="CloudSmoker2">
</div>

<h3>
  <span class="v1-only">cloudSmoker BBQ Temperature Monitor</span>
  <span class="v2-only">cloudSmoker2 BBQ Temperature Monitor</span>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; MIT Licence
</h3>
<hr>

<!-- THE INTELLIGENT ROUTING ENGINE -->
<style>
  /* By default, hide the V2 assets so it safely fallbacks to V1 layout */
  .v2-only { display: none !important; }
  .v1-only { display: inline-block !important; }

  /* IF the browser URL contains 'V2', 'v2', 'cloudSmoker2', or 'Hardware-V2', swap them! */
  body[data-page^="v2"] .v1-only,
  body[data-page*="-v2"] .v1-only,
  body[data-page*="cloudsmoker2"] .v1-only {
    display: none !important;
  }
  
  body[data-page^="v2"] .v2-only,
  body[data-page*="-v2"] .v2-only,
  body[data-page*="cloudsmoker2"] .v2-only {
    display: inline-block !important;
  }
</style>