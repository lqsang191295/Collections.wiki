======================== Loading Page ========================

<div class="loading-screen">
   <div class="loading-outer">
      <div class="loading-infinityChrome">
      <div></div>
      <div></div>
      <div></div>
      </div>
      <div class="loading-infinity">
      <div> <span></span></div>
      <div> <span></span></div>
      <div> <span></span></div>
      </div> 
   </div>
</div>
  
<script type="text/javascript">
   (function() {
      var pushState = history.pushState;
  
      history.pushState = function() {
          pushState.apply(history, arguments);
          window.dispatchEvent(new Event('pushstate'));
          window.dispatchEvent(new Event('locationchange'));
      };
  
      window.addEventListener('popstate', function() {
          window.dispatchEvent(new Event('locationchange'))
      });
  })();

  window.addEventListener('locationchange', function(){
      var loadingScreen = document.getElementsByClassName("loading-screen");

      console.log('onlocationchange event occurred!', loadingScreen);

      if(!loadingScreen || loadingScreen.length === 0) return
      
      loadingScreen[0].style.display = 'flex'

      console.log('document.readyState === ', document.readyState)

      let stateCheck = setInterval(() => {
         if (document.readyState === 'complete') {
            clearInterval(stateCheck);

            loadingScreen[0].style.display = 'none'
         }
      }, 1000);
   })
</script>

<style>
.loading-screen {
   width: 100%;
   height: 100%;
   background-color: #cccccc69;
   display: none;
   position: fixed;
   top: 0;
   z-index: 99;
}   
.loading-outer {
  position: relative;
  margin: auto;
  width: 100%;
  text-align: center;
  height: 200px;
  padding-top: 50px;
}

.loading-infinity {
  width: 120px;
  height: 60px;
  position: relative;
  margin: auto;
    z-index: 1;
}

.loading-infinity div,
.loading-infinity span {
  position: absolute;
}

.loading-infinity div {
  top: 0;
  left: 50%;
  width: 60px;
  height: 60px;
  animation: rotate 6.9s linear infinite;
}

.loading-infinity div span {
  left: -8px;
  top: 50%;
  margin: -8px 0 0;
  width: 16px;
  height: 16px;
  display: block;
  background: #ff4c60;
  box-shadow: 2px 2px 8px rgba(255, 76, 96, 0.09);
  border-radius: 50%;
  transform: rotate(90deg);
  animation: move 6.9s linear infinite;
}
.loading-infinity div span:before,
.loading-infinity div span:after {
  content: "";
  position: absolute;
  display: block;
  border-radius: 50%;
  width: 14px;
  height: 14px;
  background: inherit;
  top: 50%;
  left: 50%;
  margin: -7px 0 0 -7px;
  box-shadow: inherit;
}
.loading-infinity div span:before {
  animation: drop1 0.8s linear infinite;
}
.loading-infinity div span:after {
  animation: drop2 0.8s linear infinite 0.4s;
}
.loading-infinity div:nth-child(2) {
  animation-delay: -2.3s;
}
.loading-infinity div:nth-child(2) span {
  animation-delay: -2.3s;
}
.loading-infinity div:nth-child(3) {
  animation-delay: -4.6s;
}
.loading-infinity div:nth-child(3) span {
  animation-delay: -4.6s;
}
.loading-infinityChrome {
  width: 128px;
  height: 60px;
  margin: auto;
}
.loading-infinityChrome div {
  position: absolute;
  width: 16px;
  height: 16px;
  background: #ff4c60;
  box-shadow: 2px 2px 8px rgba(255, 76, 96, 0.09);
  border-radius: 50%;
  animation: moveSvg 6.9s linear infinite;
  -webkit-filter: url(#goo);
  filter: url(#goo);
  transform: scaleX(-1);
  offset-path: path(
    "M64.3636364,29.4064278 C77.8909091,43.5203348 84.4363636,56 98.5454545,56 C112.654545,56 124,44.4117395 124,30.0006975 C124,15.5896556 112.654545,3.85282763 98.5454545,4.00139508 C84.4363636,4.14996252 79.2,14.6982509 66.4,29.4064278 C53.4545455,42.4803627 43.5636364,56 29.4545455,56 C15.3454545,56 4,44.4117395 4,30.0006975 C4,15.5896556 15.3454545,4.00139508 29.4545455,4.00139508 C43.5636364,4.00139508 53.1636364,17.8181672 64.3636364,29.4064278 Z"
  );
}
.loading-infinityChrome div:before,
.loading-infinityChrome div:after {
  content: "";
  position: absolute;
  display: block;
  border-radius: 50%;
  width: 14px;
  height: 14px;
  background: inherit;
  top: 50%;
  left: 50%;
  margin: -7px 0 0 -7px;
  box-shadow: inherit;
}
.loading-infinityChrome div:before {
  animation: drop1 0.8s linear infinite;
}
.loading-infinityChrome div:after {
  animation: drop2 0.8s linear infinite 0.4s;
}
.loading-infinityChrome div:nth-child(2) {
  animation-delay: -2.3s;
}
.loading-infinityChrome div:nth-child(3) {
  animation-delay: -4.6s;
}
@keyframes moveSvg {
  0% {
    offset-distance: 0%;
  }
  25% {
    background: #6c6ce5;
  }
  75% {
    background: #ffd15c;
  }
  100% {
    offset-distance: 100%;
  }
}
@keyframes rotate {
  50% {
    transform: rotate(360deg);
    margin-left: 0;
  }
  50.0001%,
  100% {
    margin-left: -60px;
  }
}
@keyframes move {
  0%,
  50% {
    left: -8px;
  }
  25% {
    background: #ffd15c;
  }
  75% {
    background: #6c6ce5;
  }
  50.0001%,
  100% {
    left: auto;
    right: -8px;
  }
}
@keyframes drop1 {
  100% {
    transform: translate(32px, 8px) scale(0);
  }
}
@keyframes drop2 {
  0% {
    transform: translate(0, 0) scale(0.9);
  }
  100% {
    transform: translate(32px, -8px) scale(0);
  }
}

@-webkit-keyframes wave-animation1 {
  0% {
    background-position: 0 0;
  }
  100% {
    background-position: 1601px 0;
  }
}
@-moz-keyframes wave-animation1 {
  0% {
    background-position: 0 0;
  }
  100% {
    background-position: 1601px 0;
  }
}
@-o-keyframes wave-animation1 {
  0% {
    background-position: 0 0;
  }
  100% {
    background-position: 1601px 0;
  }
}
@keyframes wave-animation1 {
  0% {
    background-position: 0 0;
  }
  100% {
    background-position: 1601px 0;
  }
}

</style>
