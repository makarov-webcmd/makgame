<script setup>

</script>

<template>
<div class="main-header">
  <div class="header-logo">
    <div class="logo">
      <svg viewBox="0 0 300 320" xmlns="http://www.w3.org/2000/svg" fill="none">
      <!-- ЩИТ -->
      <path d="M150 300 C75 270 50 230 40 170 L40 90 L150 40 L260 90 L260 170 C250 230 225 270 150 300 Z"
            stroke="white" stroke-width="12" stroke-linejoin="round"/>

      <!-- СИЛУЭТ ШЛЕМА ВНУТРИ -->
      <path d="M75 200 Q65 140 105 110 Q150 80 195 105 Q235 130 228 190"
            stroke="white" stroke-width="12" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M95 195 L120 135 L150 170 L180 135 L205 195"
            stroke="white" stroke-width="12" stroke-linecap="round" stroke-linejoin="round"/>
      <rect x="70" y="145" width="10" height="30" rx="2" fill="white"/>
      <rect x="60" y="155" width="30" height="10" rx="2" fill="white"/>
      <circle cx="225" cy="150" r="6" fill="white"/>
      <circle cx="240" cy="165" r="6" fill="white"/>
      <circle cx="210" cy="165" r="6" fill="white"/>
      <circle cx="225" cy="180" r="6" fill="white"/>
      <path d="M110 125 Q150 110 190 125" stroke="white" stroke-width="8" stroke-linecap="round"/>
    </svg>
    </div>
    <div class="logo-inner">MGS</div>
  </div>
  <div class="header-item-search">
    <input class="header-item-search-input" type="search" placeholder="" required />
    <label for="search-input">Search...</label>
  </div>
  <div class="header-nav">
    <div class="header-nav-item">
      <svg viewBox="0 0 24 24" class="nav-icon">
        <path d="M3 10L12 3L21 10V20H3V10Z" stroke="white" stroke-width="2" stroke-linejoin="round"/>
        <path d="M9 21V14H15V21" stroke="white" stroke-width="2" stroke-linecap="round"/>
      </svg>
      Home
    </div>

    <div class="header-nav-item">
      <svg viewBox="0 0 24 24" class="nav-icon">
        <path d="M6 12H4L3 14V17C3 18.1 3.9 19 5 19H8L9 17V14L8 12H6Z" stroke="white" stroke-width="2"/>
        <path d="M18 12H16L15 14V17L16 19H19C20.1 19 21 18.1 21 17V14L20 12H18Z" stroke="white" stroke-width="2"/>
        <circle cx="9" cy="7" r="2" fill="white"/>
        <circle cx="15" cy="7" r="2" fill="white"/>
      </svg>
      Game
    </div>

    <div class="header-nav-item">
      <svg viewBox="0 0 24 24" class="nav-icon">
        <path d="M3 5H21V19H3V5Z" stroke="white" stroke-width="2"/>
        <path d="M7 9H17" stroke="white" stroke-width="2" stroke-linecap="round"/>
        <path d="M7 13H14" stroke="white" stroke-width="2" stroke-linecap="round"/>
      </svg>
      News
    </div>
  </div>
</div>

</template>

<style scoped lang="scss">
.main-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 2rem;
  height: 90px;
  background: rgba(255, 255, 255, 0.03);
  color: #fff;
  text-transform: uppercase;
  font-family: "Orbitron", sans-serif;
  letter-spacing: 2px;

  /* ЛОГО БЛОК */
  .header-logo {
    display: flex;
    align-items: center;
    gap: 1.2rem;

    .logo svg {
      width: 55px;
      filter: drop-shadow(0 0 4px rgba(255,255,255,0.6));
      transition: 0.3s ease;
    }

    /* Hover — лёгкое свечение */
    &:hover svg {
      filter: drop-shadow(0 0 8px rgba(255,255,255,0.9));
      transform: scale(1.05);
      cursor: pointer;
    }

    .logo-inner {
      font-size: 1.7rem;
      font-weight: 700;
      color: #ffffff;
      text-shadow: 0 0 6px rgba(255,255,255,0.6);
      transition: 0.25s ease;
    }

    &:hover .logo-inner {
      text-shadow: 0 0 12px rgba(255,255,255,1);
      transform: translateY(-2px);
      cursor: pointer;
    }
  }
  .header-item-search {
    position: relative;
    flex: 1;
    display: flex;
    justify-content: flex-start;
    margin: 3rem;

    input {
      width: 90%;
      height: 2.6rem;
      border-radius: 3rem;
      background: rgba(255, 255, 255, 0.08);
      border: none;
      color: #fff;
      padding-left: 1.2rem;
      font-size: 1rem;
      outline: none;
      transition: background 0.3s ease, box-shadow 0.3s ease, transform 0.3s ease;

      &:focus {
        transform: scale(1.1);
      }
    }

    label {
      position: absolute;
      top: 50%;
      left: 15px;
      transform: translateY(-50%) ;
      text-transform: capitalize;
      color: rgba(255, 255, 255, 0.12);
      pointer-events: none;
      transition: 0.3s ease;
    }

    input:focus + label,
    input:valid + label {
      top: 0.1rem;
      transform: translateY(0);
      font-size: 0.8rem;
      opacity: 0.8;
    }
  }


  /* НАВИГАЦИЯ */
  .header-nav {
    display: flex;
    gap: 2rem;
    align-items: center;

    .nav-icon {
      width: 18px;
      height: 18px;
      margin-right: .4rem;
      filter: drop-shadow(0 0 4px rgba(255, 255, 255, 0.3));
      transition: 0.2s ease;
    }

    .header-nav-item {
      display: flex;
      align-items: center;
      gap: .5rem;
      cursor: pointer;
      font-size: 1rem;
      padding: .3rem .8rem;
      border-radius: 6px;
      transition: 0.25s ease;
      color: #cccccc;

      &:hover {
        color: #ffffff;
        text-shadow: 0 0 6px rgba(255, 255, 255, 0.8);

        .nav-icon {
          transform: translateY(-2px);
          filter: drop-shadow(0 0 6px rgba(255, 255, 255, 0.8));
        }
      }
    }
  }
}
</style>