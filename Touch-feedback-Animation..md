#####  Touch feedback Animation. 

To make touch feedback animation, write style 
<style name="SelectableItemTheme">
    <item name="colorControlHighlight">@color/ripple_color</item>
</style>
Then:
<style name="SelectableItemBackground">
    <item name="android:theme">@style/SelectableItemTheme</item>
    <item name="android:background">?attr/selectableItemBackground</item>
</style>
 and define that style in your Views

 


