```
// using GoogleMobileAds.Api;
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using Firebase.Analytics;
#if OMNILATENT_ADMOB
using Omnilatent.AdMob;
#endif
using Omnilatent.ScenesManager;
using Omnilatent.Utils;

//Dependencies: AdsManager & FirebaseManager
/// <summary>
/// Show error dialog when load reward ads failed.
/// </summary>
public class HandleAdsManagerMessage : MonoBehaviour
{
    const string fbParamMessage = "message";
    public const string LoadingScreenPath = "LoadingScreen_ad";

    private void Start()
    {
        AdsManager.onAdLoadFailed += LogError;
        AdsManager.showErrorMessage += ShowError;
        if (AdsManager.Initialized) { OnAdsManagerInit(true); }
        else { AdsManager.OnInitializedEvent += OnAdsManagerInit; }

        AdsManager.onToggleLoading += OnToggleLoading;
        AdsManager.OnInterAdClosedEvent += OnInterAdClosed;
        AdsManager.OnRewardAdClosedEvent += OnRewardAdClosed;
    }

    private void OnToggleLoading(bool loading)
    {
        if (loading) { LoadingAnywhere.Show(LoadingScreenPath); }
        else { LoadingAnywhere.Hide(LoadingScreenPath); }
    }

    private void OnAdsManagerInit(bool success)
    {
#if OMNILATENT_ADMOB
        HandleAdmobManagerMessage.InitListener(success);
#endif
    }

    public static void LogError(string message, string placementName)
    {
        if (message.Length >= 40)
        {
            message = message.Substring(0, 39);
            Debug.LogWarning("Error message is longer than 40 characters. Excess characters will be trimmed");
        }

        FirebaseManager.LogEvent($"AdsError_{placementName}", fbParamMessage, message);
    }

    public static void ShowError(RewardResult msg, string placementName)
    {
        string text = string.Format("There was a problem displaying this ads. {0}. Please try again later.", msg.message);
        Manager.Add(PopupController.POPUP_SCENE_NAME, new PopupData(PopupType.OK, text));
    }

    /*public static void ShowMessage(string msg)
    {
        MessagePopup messagePrefab = Resources.Load<MessagePopup>("MessagePopupCanvas");
        if (messagePrefab != null)
        {
            MessagePopup messagePopup = Instantiate(messagePrefab);
            messagePrefab.Setup(msg);
        }
        else
        {
            Debug.LogError($"[No message prefab found] {msg}");
        }
    }*/

    const string InterAdClosedTotal = "InterAdClosedTotal";
    const string RewardAdClosedTotal = "RewardAdClosedTotal";

    private void OnInterAdClosed(AdPlacement.Type type, bool success)
    {
        if (!success) return;
        int adCount = PlayerPrefs.GetInt(InterAdClosedTotal, 0);
        adCount++;
        PlayerPrefs.SetInt(InterAdClosedTotal, adCount);
        PlayerPrefs.Save();
        if (adCount % 5 == 0 && adCount <= 20)
        {
            FirebaseManager.LogEvent($"Camp_InterClose_{adCount}");
        }

        FirebaseManager.LogEvent("InterClose", "count", adCount.ToString());
    }

    private void OnRewardAdClosed(AdPlacement.Type type, RewardResult result)
    {
        if (!result.IsFinished) return;
        int adCount = PlayerPrefs.GetInt(RewardAdClosedTotal, 0);
        adCount++;
        PlayerPrefs.SetInt(RewardAdClosedTotal, adCount);
        PlayerPrefs.Save();
        bool logEvent = adCount % 5 == 0 && adCount <= 20;
        if (logEvent)
        {
            Debug.Log($"adCount: {adCount} {logEvent}");
            FirebaseManager.LogEvent($"Camp_RewardedComplete_{adCount}");
        }

        FirebaseManager.LogEvent("RewardedComplete",
            new Parameter("count", adCount.ToString()),
            new Parameter("placement_id", type.ToString()));
    }
}
```