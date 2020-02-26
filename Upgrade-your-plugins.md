# Upgrade your plugins

## From 10.3.2 to 10.3.3

1. Adds the newly created assembly to your project references: Comos.Walkinside.Common.dll
2. Some types have been moved from one namespace to another: try using Comos.Walkinside.Common or Comos.Walkinside.Viewer.
3. Math types have been moved to Comos.Walkinside.Common.dll and have been renamed to:
    + Comos.Walkinside.Common.Math.Point3d
    + Comos.Walkinside.Common.Math.Vector2d
    + Comos.Walkinside.Common.Math.Vector3d 
    + Comos.Walkinside.Common.Math.Vector4d
    + Comos.Walkinside.Common.Math.AxisAlignedBox
4. vrcontext.walkinside.sdk.IVRLabelManager has been renamed to Comos.Walkinside.Viewer.ILabelManager
5. Selection API has been revamped from scratch, please use IVRViewerSDk.Selection.