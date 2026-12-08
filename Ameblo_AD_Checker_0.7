// ==UserScript==
// @name        Ameblo AD Checker
// @namespace        http://tampermonkey.net/
// @version        0.7
// @description        ブログページでADの生成数をカウントする 「Pause」
// @author        Ameba Blog User
// @match        https://ameblo.jp/*
// @icon        https://www.google.com/s2/favicons?sz=64&domain=ameblo.jp
// @noframes
// @grant        none
// @updateURL        https://github.com/personwritep/Ameblo_AD_Checker/raw/main/Ameblo_AD_Checker.user.js
// @downloadURL        https://github.com/personwritep/Ameblo_AD_Checker/raw/main/Ameblo_AD_Checker.user.js
// ==/UserScript==


let ad_c=[];


let target=document.querySelector('head > title');
let monitor=new MutationObserver(main);
monitor.observe(target, { childList: true });

main();

function main(){
    let display=0;

    let read_json=localStorage.getItem('Ameblo_AD'); // ローカルストレージ 保存名

    ad_c=JSON.parse(read_json) || [];
    while(ad_c.length < 20){
        ad_c.push([0, '']); }

    ad_c[1][1]='._fuJixpC4'; // 下部 google_ads_iframe 2026.01 // 10520
    ad_c[2][1]='[id^="div-gpt-ad"]'; // 10190
    ad_c[3][1]='.subAdBannerHeader'; // 10130
    ad_c[4][1]='.subAdBannerArea'; // 10084
    ad_c[5][1]='#sideTopBanner'; // 8805
    ad_c[6][1]='#sideBottomBanner'; // 4404
    ad_c[7][1]='#sideMiddleBanner'; // 3735
    ad_c[8][1]='.skin-entryAd'; // 2462
    ad_c[9][1]='[data-is-auto-gen-slot="true"]'; // 596
    ad_c[10][1]='#rise-interstitial-area'; // ブログページ モーダルAD // 339
    ad_c[11][1]='.gpt-frame'; // 133
    ad_c[12][1]='[data-tag-type="auto_ad"]'; // 120
    ad_c[13][1]='[id*="vid-container"]'; // 2026.02 // 46
    ad_c[14][1]='[id^="ad_is"]'; // 4
    ad_c[15][1]='[id^="harzsgqwh"]'; // 2026.11～
    ad_c[16][1]='._xn-24D8-'; // 2026.11～
    ad_c[17][1]='#ambHeader'; // Reference

    write_local();


    let pos=0;
    document.addEventListener("scroll", ()=>{
        let st=document.documentElement.scrollTop;
        let page=document.documentElement.scrollHeight;
        if(st>page/8){
            if(pos<1){
                pos=1;
                elem_check();
                write_local();
                if(display==1){
                    disp(); }}}
        if(st>page*2/3){
            if(pos<2){
                pos=2;
                elem_check();
                write_local();
                if(display==1){
                    disp(); }}}
        if(st+1200>page){
            if(pos<3){
                pos=3;
                elem_check();
                write_local();
                if(display==1){
                    disp(); }}}});



    window.addEventListener('keydown', check_key);
    function check_key(event){
        if(event.keyCode==19){ // ショートカット「Pause」
            event.preventDefault();
            event.stopImmediatePropagation();
            if(display==0){
                display=1;
                disp(); }
            else{
                display=0;
                disp_close(); }}}



    function elem_check(){
        for(let k=1; k<ad_c.length; k++){
            if(ad_c[k][1]!=''){
            let ad=document.querySelector(ad_c[k][1]);
            if(ad){
                ad_c[k][0]+=1; }}}

    } // elem_check()




    function disp(){
        let read_json=localStorage.getItem('Ameblo_AD'); // ローカルストレージ 保存名
        ad_c=JSON.parse(read_json);


        let log=
            '<div id="aac"><ul></ul>'+
            '<style>#aac { position: fixed; top: 100px; left: 40px; z-index: calc(infinity); '+
            'font: normal 16px/20px Meiryo; color: #000; '+
            'padding: 12px 20px; background: #fff; border: 1px solid #aaa; } '+
            '#aac ul { list-style: none; margin: 0; padding: 0; } '+
            '.add_count { display: inline-block; width: 60px; } '+
            '</style></div>'

        if(!document.querySelector('#aac')){
            document.body.insertAdjacentHTML('beforeend', log); }

        let log_list='';

        log_list+='<li>Checker 2026.12</li>';

        for(let k=1; k< ad_c.length; k++){
            let num=k.toString().padStart(2, '0');
            log_list+=
                '<li>AD '+ num +
                ' : <span class="add_count">'+ ad_c[k][0] +'</span>'+ ad_c[k][1] +'</li>'; }

        let aac_ul=document.querySelector('#aac ul');
        if(aac_ul){
            aac_ul.innerHTML=log_list; }

    } // disp()



    function disp_close(){
        if(document.querySelector('#aac')){
            document.querySelector('#aac').remove(); }}



    function write_local(){
        let write_json=JSON.stringify(ad_c);
        localStorage.setItem('Ameblo_AD', write_json); } // ローカルストレージ 保存名

} // main()
