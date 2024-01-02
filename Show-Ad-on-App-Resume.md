Create a MonoBehaviour class with the name ShowAdOnAppResume:

```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

namespace Omnilatent.AdsMediation
{
    /// <summary>
    /// To use, you must preload an App Open Ad first by calling AdsManager.Instance.RequestAppOpenAd() before OnApplicationPause() is called
    /// </summary>
    public class ShowAdOnAppResume : MonoBehaviour
    {
        AdPlacement.Type appOpenAdPlacement = AdPlacement.Game_Resume_AppOpen;
        AdPlacement.Type? showingBanner; //cache showing banner to re-show it after hiding for Open Ad
        BannerTransform showingBannerTransform;
        bool showAdOnResume = true;
        public static bool overrideShowAdOnResume = true; //for setting show/don't show ad from other class
        static int resumeCountWithoutAd = 0; //if > 0, don't show open ad. Decrease by 1 every time user resume game

        float timerShowAd;
        public static float timeBetweenAppOpenAdSec = 3f; //wait minimum 3 sec between app open. for fix issue with multiple call to OnApplicationPause on iOS
        enum State { Ready, OnCooldown }
        State state;

        private void Start()
        {
            //have to move the fetch config to Start since placing them in OnApplicationPause make the game freeze when play in editor
            /*FirebaseRemoteConfigHelper.CheckAndHandleFetchConfig((sender, success) =>
            {
                if (success)
                {
                    showAdOnResume = true;
                }
            });*/
            DontDestroyOnLoad(gameObject);
        }

        /// <summary>
        /// Do not show App Open Ad on next game resume
        /// </summary>
        public static void SetNotShowAdOnNextResume()
        {
            resumeCountWithoutAd = 1;
        }

        bool ShowingFullScreenAd() { return AdsManager.Instance.ShowingInterstitial || AdsManager.Instance.ShowingRewardAd || AdsManager.Instance.ShowingAppOpenAd; }

        private void OnOpenAdClose(bool isSuccess)
        {
            //Preload next Open Ad
            AdsManager.Instance.RequestAppOpenAd(appOpenAdPlacement);

            //.Log($"showingBanner null {showingBanner == null}. showingBannerTransform null {showingBannerTransform == null}");

            //Re-show banner
            if (showingBanner != null && showingBannerTransform != null)
            {
                AdsManager.Instance.ShowBanner(showingBanner.Value, showingBannerTransform);
                showingBanner = null;
                showingBannerTransform = null;
            }
        }

        public void SetAdPlacement(AdPlacement.Type adPlacement)
        {
            appOpenAdPlacement = adPlacement;
        }

        public void OnApplicationPause(bool paused)
        {
            if (!AdsManager.Initialized) { return; }

            if (!paused && showAdOnResume && overrideShowAdOnResume && !ShowingFullScreenAd() && state == State.Ready)
            {
                //.Log($"ShowAdOnAppResume OnApplicationPause {paused}");
                if (resumeCountWithoutAd <= 0)
                {
                    // Display the app open ad when the app is foregrounded
                    //If a banner is showing, store banner config and hide it
                    if (AdsManager.Instance.CurrentShowingBanner.HasValue)
                    {
                        showingBanner = AdsManager.Instance.CurrentShowingBanner.Value;
                        showingBannerTransform = new BannerTransform(AdsManager.Instance.CurrentShowingBannerTransform.adPosition);
                    }
                    if (showingBanner != null)
                    {
                        AdsManager.Instance.HideBanner();
                    }

                    AdsManager.Instance.ShowAppOpenAd(appOpenAdPlacement, OnOpenAdClose);
                    timerShowAd = 0f;
                    state = State.OnCooldown;
                }
                else if (resumeCountWithoutAd > 0)
                {
                    resumeCountWithoutAd--;
                }

                if (resumeCountWithoutAd < 0) resumeCountWithoutAd = 0;
            }
        }

        private void Update()
        {
            if (state == State.OnCooldown)
            {
                if (timerShowAd < timeBetweenAppOpenAdSec)
                {
                    timerShowAd += Time.deltaTime;
                }
                else
                {
                    state = State.Ready;
                }
            }
        }
    }
}
```

Place this script in the first scene of the game.

This script will show an App Open ad when the game is resumed from background.

When the ad is shown, if a banner ad is showing, it will remember the setting of the banner.

When the ad is closed, the saved banner will be restored.