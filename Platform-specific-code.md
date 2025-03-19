Avalonia has the OnPlatform markup extension which allows you to have conditional layout in your markup.

Consolonia adds **console:OnPlatform** which extends OnPlatform with Console as a targeted platform 

(https://docs.avaloniaui.net/docs/guides/platforms/platform-specific-code/xaml) )

This enables conditional markup in string markup
```xaml
<TextBlock Text="{console:OnPlatformEx 'Unknown', Windows='Windows', Console='Console', Linux='Linux'}" />
```
and enables full blown conditional markup in xaml
```xaml
  <console:OnPlatformEx>
      <console:OnPlatformEx.Default>
          <TextBlock Text="this is not console platform "/>
      </console:OnPlatformEx.Default>
      <console:OnPlatformEx.Console>
              <TextBlock Text="this is console platform "/>
      </console:OnPlatformEx.Console>
  </console:OnPlatformEx>
```
![image](https://github.com/user-attachments/assets/38cc47f1-5dc7-411f-9e0f-5cd6c51edbae)
