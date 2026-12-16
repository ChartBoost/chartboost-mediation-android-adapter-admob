# Changelog

Note the first digit of every adapter version corresponds to the major version of the Chartboost Mediation SDK compatible with that adapter. 
Adapters are compatible with any Chartboost Mediation SDK version within that major version.

All official releases can be found on this repository's [releases page](https://github.com/ChartBoost/chartboost-mediation-android-adapter-admob/releases).

## Table of Contents
- [Mediation 5](#mediation-5)
- [Mediation 4](#mediation-4)

## Mediation 5

### 5.25.6.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 25.6.0.

### 5.25.5.0.1
- Fix the inverted CCPA opt-out mapping. Restricted data processing (`rdp=1`) is now sent when the user has opted out of sale (`CCPA_OPT_IN` denied) and not sent when they haven't. It was the other way around.

### 5.25.5.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 25.5.0.

### 5.25.4.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 25.4.0.

### 5.25.3.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 25.3.0.
- Requires Kotlin 2.3.

### 5.25.2.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 25.2.0.

### 5.25.1.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 25.1.0.

### 5.25.0.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 25.0.0.

### 5.24.9.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 24.9.0.

### 5.24.7.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 24.7.0.

### 5.24.6.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 24.6.0.

### 5.24.5.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 24.5.0.

### 5.24.4.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 24.4.0.

### 5.24.3.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 24.3.0.

### 5.24.2.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 24.2.0.

### 5.23.6.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 23.6.0.

### 5.23.5.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 23.5.0.

### 5.23.4.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 23.4.0.

### 5.23.3.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 23.3.0.

### 5.23.2.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 23.2.0.
- This version of the adapter supports Chartboost Mediation SDK version 5.+.

## Mediation 4

### 4.22.3.0.6
- Initialization of `MobileAds` SDK on the `IO` context.

### 4.22.3.0.5
- Fix memory leaks that could occur when fullscreen ads are shown from an `Activity`.

### 4.22.3.0.4
- Offload `setRequestConfiguration()` and `disableMediationAdapterInitialization()` calls to background threads to avoid ANRs. 

### 4.22.3.0.3
- Add support for adaptive banner sizes.

### 4.22.3.0.2
- Updated to handle recent AdFormat changes.

### 4.22.3.0.1
- Guard against multiple continuation resumes wherever possible.

### 4.22.3.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 22.3.0.

### 4.22.2.0.1
- Offload `setRequestConfiguration()` and `disableMediationAdapterInitialization()` calls to background threads to avoid ANRs.

### 4.22.2.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 22.2.0.

### 4.22.1.0.2
- Offload `setRequestConfiguration()` and `disableMediationAdapterInitialization()` calls to background threads to avoid ANRs.

### 4.22.1.0.1
- Guard against multiple continuation resumes wherever possible.

### 4.22.1.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 22.1.0.

### 4.21.5.0.2
- Added support for rewarded interstitial ad format.

### 4.21.5.0.1
- Updated the dependency on Chartboost Mediation SDK to 4.0.0.

### 4.21.5.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 21.5.0.

### 4.21.4.0.1
- Updated the dependency on Chartboost Mediation SDK to 4.0.0.

### 4.21.4.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 21.4.0.

### 4.21.3.0.1
- Updated the dependency on Chartboost Mediation SDK to 4.0.0.

### 4.21.3.0.0
- This version of the adapter has been certified with Google Mobile Ads SDK 21.3.0.
