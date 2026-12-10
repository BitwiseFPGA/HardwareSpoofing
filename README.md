---
description: Welcome to your team’s developer platform
layout:
  width: wide
  title:
    visible: false
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Welcome

## The End

This guide will no longer be updated. However, all the information, research, and work shared here will remain available for anyone who wishes to continue where I left off.

I hope this guide has been useful to those who took the time to read it, learn from it, or build upon it.

Everything has to come to an end eventually, but that does not mean the work has to stop. If someone finds this information valuable enough to carry it forward, then the time and effort put into creating it will have served its purpose.

Thank you to everyone who followed along, supported the work, and contributed in their own way.

**This is where my part ends. What happens next is up to you.**

Goodbye, and take care.

***

> Razer product has serials

```powershell
$ErrorActionPreference='Stop'
Add-Type @'
using System;
using System.Collections.Generic;
using System.Runtime.InteropServices;
using System.Text;
using Microsoft.Win32.SafeHandles;
public class HidIdentityRecord {
 public string Path,Manufacturer,Product,DescriptorSerial,VendorSerial,ResponseHex,Error;
 public int Usage,UsagePage,FeatureReportBytes,SendError,ReceiveError;
 public bool QuerySent,ResponseReceived,ResponseChecksumValid,ResponseValidated;
}
public static class HidIdentityReader {
 [StructLayout(LayoutKind.Sequential)] struct IFace { public int size;public Guid guid;public int flags;public IntPtr reserved; }
 [DllImport("hid.dll")] static extern void HidD_GetHidGuid(out Guid g);
 [DllImport("setupapi.dll",CharSet=CharSet.Unicode,SetLastError=true)] static extern IntPtr SetupDiGetClassDevs(ref Guid g,string e,IntPtr parent,uint flags);
 [DllImport("setupapi.dll",SetLastError=true)] static extern bool SetupDiEnumDeviceInterfaces(IntPtr set,IntPtr dev,ref Guid g,uint idx,ref IFace face);
 [DllImport("setupapi.dll",CharSet=CharSet.Unicode,SetLastError=true)] static extern bool SetupDiGetDeviceInterfaceDetail(IntPtr set,ref IFace face,IntPtr detail,int size,out int required,IntPtr dev);
 [DllImport("setupapi.dll")] static extern bool SetupDiDestroyDeviceInfoList(IntPtr set);
 [DllImport("kernel32.dll",CharSet=CharSet.Unicode,SetLastError=true)] static extern SafeFileHandle CreateFile(string p,uint access,uint share,IntPtr security,uint creation,uint flags,IntPtr template);
 [DllImport("hid.dll",SetLastError=true)] static extern bool HidD_GetManufacturerString(SafeFileHandle h,byte[] b,int size);
 [DllImport("hid.dll",SetLastError=true)] static extern bool HidD_GetProductString(SafeFileHandle h,byte[] b,int size);
 [DllImport("hid.dll",SetLastError=true)] static extern bool HidD_GetSerialNumberString(SafeFileHandle h,byte[] b,int size);
 [DllImport("hid.dll",SetLastError=true)] static extern bool HidD_GetPreparsedData(SafeFileHandle h,out IntPtr d);
 [DllImport("hid.dll")] static extern bool HidD_FreePreparsedData(IntPtr d);
 [DllImport("hid.dll")] static extern int HidP_GetCaps(IntPtr d,byte[] caps);
 [DllImport("hid.dll",SetLastError=true)] static extern bool HidD_SetFeature(SafeFileHandle h,byte[] b,int size);
 [DllImport("hid.dll",SetLastError=true)] static extern bool HidD_GetFeature(SafeFileHandle h,byte[] b,int size);
 static string S(byte[] b){return Encoding.Unicode.GetString(b).TrimEnd('\0');}
 public static List<HidIdentityRecord> Read(){
  var results=new List<HidIdentityRecord>();Guid g;HidD_GetHidGuid(out g);
  IntPtr set=SetupDiGetClassDevs(ref g,null,IntPtr.Zero,18);
  try {for(uint idx=0;;idx++){
   var face=new IFace();face.size=Marshal.SizeOf(typeof(IFace));
   if(!SetupDiEnumDeviceInterfaces(set,IntPtr.Zero,ref g,idx,ref face))break;
   int size;SetupDiGetDeviceInterfaceDetail(set,ref face,IntPtr.Zero,0,out size,IntPtr.Zero);
   IntPtr detail=Marshal.AllocHGlobal(size);
   string path;
   try{Marshal.WriteInt32(detail,IntPtr.Size==8?8:6);if(!SetupDiGetDeviceInterfaceDetail(set,ref face,detail,size,out size,IntPtr.Zero))continue;path=Marshal.PtrToStringUni(IntPtr.Add(detail,4));}
   finally{Marshal.FreeHGlobal(detail);}
   var r=new HidIdentityRecord();r.Path=path;results.Add(r);
   using(var handle=CreateFile(path,0,3,IntPtr.Zero,3,0,IntPtr.Zero)){
    if(handle.IsInvalid){r.Error="Open error "+Marshal.GetLastWin32Error();continue;}
    byte[] b=new byte[512];if(HidD_GetManufacturerString(handle,b,b.Length))r.Manufacturer=S(b);
    b=new byte[512];if(HidD_GetProductString(handle,b,b.Length))r.Product=S(b);
    b=new byte[512];if(HidD_GetSerialNumberString(handle,b,b.Length))r.DescriptorSerial=S(b);
    IntPtr pp;if(HidD_GetPreparsedData(handle,out pp)){try{b=new byte[64];if(HidP_GetCaps(pp,b)>=0){r.Usage=BitConverter.ToUInt16(b,0);r.UsagePage=BitConverter.ToUInt16(b,2);r.FeatureReportBytes=BitConverter.ToUInt16(b,8);}}finally{HidD_FreePreparsedData(pp);}}
    // Only the known Razer Cobra control interface. Command 00/82 queries serial.
    if(path.ToLowerInvariant().Contains("vid_1532&pid_00a3&mi_00")){
     var request=new byte[91];request[2]=0xff;request[6]=0x16;request[8]=0x82;
     for(int j=3;j<89;j++)request[89]^=request[j];
     r.QuerySent=HidD_SetFeature(handle,request,request.Length);if(!r.QuerySent){r.SendError=Marshal.GetLastWin32Error();continue;}
     System.Threading.Thread.Sleep(20);
     var response=new byte[91];r.ResponseReceived=HidD_GetFeature(handle,response,response.Length);
     if(!r.ResponseReceived){r.ReceiveError=Marshal.GetLastWin32Error();continue;}
     r.ResponseHex=BitConverter.ToString(response);byte crc=0;for(int j=3;j<89;j++)crc^=response[j];
     r.ResponseChecksumValid=(crc==response[89]);
     r.ResponseValidated=r.ResponseChecksumValid&&response[1]==2&&response[2]==0xff&&response[6]==0x16&&response[7]==0&&response[8]==0x82;
     if(r.ResponseValidated)r.VendorSerial=Encoding.ASCII.GetString(response,9,22).TrimEnd('\0');
    }
   }
  }}finally{SetupDiDestroyDeviceInfoList(set);}
  return results;
 }
}
'@
$r=[HidIdentityReader]::Read()
$r | ConvertTo-Json -Depth 5 | Set-Content 'C:\Users\admin\Documents\hid-hardware-identifiers.json' -Encoding UTF8
$r | Select-Object Product,Manufacturer,DescriptorSerial,VendorSerial,FeatureReportBytes,QuerySent,ResponseValidated,SendError,ReceiveError,Error | Format-Table -AutoSize

```

> Newer generation AMD graphic card have serial numbers

```powershell
<#
.SYNOPSIS
Reads driver-reported ASIC serials from multiple AMD GPUs on 64-bit Windows.
.DESCRIPTION
Enumerates Windows adapters and their physical GPUs using read-only queries.
No administrator access, helper driver, GPU reset, firmware write or network request.
All AMD device IDs are eligible. Unsupported private driver layouts, unavailable
serials and duplicate values are reported. Live-tested on RX 9060 XT / driver
32.0.32029.2010; multi-GPU routing is fixture-tested, not tested with multiple cards.
A returned serial does not guarantee global uniqueness or reinstall persistence.

Layout: ROCm/librocdxg commit 8148b0f207953e7ed9da28dfb9cd57aca46ea4db,
shared/src/thunk_proxy/libthunk_proxy.a SHA256
8768B24E4927E658E7569CA4868024E2AEB63B2431CD606950D4FD866D502D97.
Header 0x960; ATIADAPTERINFO stride 0x260; ADAPTERINFOEX stride 0x3A00.
QueryAsicInfo reads context+0xD4C; extended info starts at context+0x260.
ProductSerialNumber is extended+0xAEC; PCI address at extended+0x894/0x895.
AMD's chain implementation supports up to four physical GPUs per logical adapter.
.EXAMPLE
.\read-gpu-asic-serial.ps1 -OutputPath .\my-amd-gpus.json
#>
param([string]$OutputPath=(Join-Path $PSScriptRoot 'gpu-asic-serial-read.json'))
$ErrorActionPreference='Stop'
if([IntPtr]::Size -ne 8){throw 'Run this reader in 64-bit PowerShell.'}
if(-not ('AmdAsicReaderV2.Reader' -as [type])){
Add-Type @'
using System;
using System.Text;
using System.Collections.Generic;
using System.Runtime.InteropServices;
namespace AmdAsicReaderV2 {
 public class Adapter { public int Index; public uint Handle; public string Luid; }
 public interface IQueryApi {
  Adapter[] Enumerate();
  byte[] Query(uint handle,int type,int size,uint physicalIndex);
  void Close(uint handle);
 }
 public class NativeApi : IQueryApi {
  [StructLayout(LayoutKind.Sequential)] struct EnumInfo {public uint Count;public IntPtr Adapters;}
  [StructLayout(LayoutKind.Sequential)] struct QueryInfo {public uint Handle;public int Type;public IntPtr Data;public uint Size;}
  [DllImport("gdi32.dll")] static extern int D3DKMTEnumAdapters2(ref EnumInfo p);
  [DllImport("gdi32.dll")] static extern int D3DKMTCloseAdapter(ref uint h);
  [DllImport("gdi32.dll")] static extern int D3DKMTQueryAdapterInfo(ref QueryInfo q);
  public Adapter[] Enumerate() {
   var e=new EnumInfo();int status=D3DKMTEnumAdapters2(ref e);
   if(status!=0)throw new Exception("Adapter count query failed: 0x"+status.ToString("X8"));
   if(e.Count==0)return new Adapter[0];
   if(e.Count>1024)throw new Exception("Implausible adapter count");
   int capacity=(int)e.Count;IntPtr p=Marshal.AllocHGlobal(capacity*20);
   try {
    Marshal.Copy(new byte[capacity*20],0,p,capacity*20);e.Adapters=p;
    status=D3DKMTEnumAdapters2(ref e);
    if(status!=0)throw new Exception("Adapter enumeration failed: 0x"+status.ToString("X8")+"; rerun if hardware changed");
    if(e.Count>capacity)throw new Exception("Adapter count changed during enumeration");
    var adapters=new List<Adapter>();
    for(int i=0;i<e.Count;i++)adapters.Add(new Adapter{Index=i,Handle=unchecked((uint)Marshal.ReadInt32(p,i*20)),Luid=unchecked((uint)Marshal.ReadInt32(p,i*20+8)).ToString("X8")+unchecked((uint)Marshal.ReadInt32(p,i*20+4)).ToString("X8")});
    return adapters.ToArray();
   }finally{Marshal.FreeHGlobal(p);}
  }
  public byte[] Query(uint handle,int type,int size,uint physicalIndex) {
   byte[] bytes=new byte[size];if(type==31)Array.Copy(BitConverter.GetBytes(physicalIndex),bytes,4);
   IntPtr p=Marshal.AllocHGlobal(size);
   try {
    Marshal.Copy(bytes,0,p,size);var q=new QueryInfo{Handle=handle,Type=type,Data=p,Size=(uint)size};int status=D3DKMTQueryAdapterInfo(ref q);
    if(status!=0)throw new Exception("Query type "+type+" failed: 0x"+status.ToString("X8"));
    Marshal.Copy(p,bytes,0,size);return bytes;
   }finally{Marshal.FreeHGlobal(p);}
  }
  public void Close(uint handle){D3DKMTCloseAdapter(ref handle);}
 }
 public class GpuResult {
  public int AdapterIndex,PhysicalAdapterIndex;
  public string AdapterName,AdapterLuid,VendorID,DeviceID,Subsystem,Revision,PCIAddress;
  public string Status,ASICSerial,RawSerialHex,SerialBytes,HeaderChecksum,Error;
  public bool HeaderChecksumValid,IndependentPCIFieldsMatch,NonzeroNonPlaceholder,DuplicateSerialInScan;
  public string Interpretation="AMD driver-reported ASIC ProductSerialNumber; not a verified board sticker serial. Global uniqueness and reboot/reinstall persistence are not established by this read. AdapterLuid is session-local; AdapterName is the logical adapter name.";
 }
 public class ScanResult {
  public string ReaderVersion="2.0";
  public int LogicalAdapterCount,SkippedNonAMDCount;
  public List<GpuResult> Devices=new List<GpuResult>();
  public List<string> EnumerationErrors=new List<string>();
 }
 public static class Reader {
  const int HeaderSize=0x960,BaseStride=0x260,ExtendedStride=0x3A00;
  static uint U32(byte[] b,int o){return BitConverter.ToUInt32(b,o);}
  static uint Header(byte[] b) {
   if(b.Length<HeaderSize)throw new Exception("Truncated AMD header");
   uint count=U32(b,8);if(count<1 || count>4)throw new Exception("Unsupported AMD chained GPU count: "+count);
   uint sum=0;for(int i=0;i<HeaderSize/4;i++){uint value=(i*4==0x8AC)?0:U32(b,i*4);sum=unchecked(sum+(value^(uint)i));}
   if(sum!=U32(b,0x8AC))throw new Exception("AMD header checksum mismatch");return count;
  }
  static void Decode(GpuResult r,byte[] ids,byte[] baseInfo,byte[] extended,int index,uint count) {
   if(Header(baseInfo)!=count || Header(extended)!=count)throw new Exception("AMD layout/count changed between reads");
   if(baseInfo.Length!=HeaderSize+count*BaseStride || extended.Length!=HeaderSize+count*ExtendedStride)throw new Exception("Unexpected AMD buffer length");
   int b=HeaderSize+index*BaseStride,x=HeaderSize+index*ExtendedStride;
   uint vendor=U32(ids,4),device=U32(ids,8),subvendor=U32(ids,12),subdevice=U32(ids,16),revision=U32(ids,20);
   if(vendor!=0x1002 || U32(baseInfo,b+0x2C)!=device || U32(baseInfo,b+0x38)!=((subdevice<<16)|subvendor) || U32(extended,x+0xA40)!=revision)throw new Exception("Independent physical GPU PCI field validation failed");
   r.HeaderChecksum=U32(extended,0x8AC).ToString("X8");r.HeaderChecksumValid=true;r.IndependentPCIFieldsMatch=true;
   r.PCIAddress=extended[x+0x894].ToString("X2")+":"+(extended[x+0x895]&31).ToString("X2")+"."+(extended[x+0x895]>>5);
   ulong serial=BitConverter.ToUInt64(extended,x+0xAEC);byte[] bytes=new byte[8];Array.Copy(extended,x+0xAEC,bytes,0,8);
   r.RawSerialHex="0x"+serial.ToString("X16");r.SerialBytes=BitConverter.ToString(bytes);
   r.NonzeroNonPlaceholder=serial!=0 && serial!=UInt64.MaxValue;
   r.Status=r.NonzeroNonPlaceholder?"Read":"Unavailable";
   if(r.NonzeroNonPlaceholder)r.ASICSerial=r.RawSerialHex;else r.Error="Driver returned a zero or all-ones placeholder, not a usable serial.";
  }
  public static ScanResult Run(IQueryApi api) {
   var result=new ScanResult();Adapter[] adapters=api.Enumerate();result.LogicalAdapterCount=adapters.Length;
   try {
    foreach(var adapter in adapters) {
     uint physicalCount;
     try {physicalCount=U32(api.Query(adapter.Handle,30,4,0),0);if(physicalCount<1 || physicalCount>64)throw new Exception("Invalid physical adapter count");}
     catch(Exception ex){result.EnumerationErrors.Add("Adapter "+adapter.Index+": "+ex.Message);continue;}
     string name=null;try {name=Encoding.Unicode.GetString(api.Query(adapter.Handle,8,2080,0),0,520).TrimEnd('\0');}catch { }
     byte[] baseInfo=null,extended=null;uint chainCount=0;string layoutError=null;bool layoutTried=false;
     for(int index=0;index<physicalCount;index++) {
      byte[] ids;
      try {ids=api.Query(adapter.Handle,31,28,(uint)index);if(ids.Length!=28)throw new Exception("Truncated PCI IDs");}
      catch(Exception ex){result.EnumerationErrors.Add("Adapter "+adapter.Index+", physical GPU "+index+": "+ex.Message);continue;}
      if(U32(ids,4)!=0x1002){result.SkippedNonAMDCount++;continue;}
      var r=new GpuResult{AdapterIndex=adapter.Index,PhysicalAdapterIndex=index,AdapterName=name,AdapterLuid=adapter.Luid,VendorID=U32(ids,4).ToString("X4"),DeviceID=U32(ids,8).ToString("X4"),Subsystem=((U32(ids,16)<<16)|U32(ids,12)).ToString("X8"),Revision=U32(ids,20).ToString("X2")};result.Devices.Add(r);
      if(!layoutTried) {
       layoutTried=true;
       try {
        chainCount=Header(api.Query(adapter.Handle,0,0xBC0,0));
        if(chainCount!=physicalCount)throw new Exception("AMD chain count does not match Windows physical adapter count");
        baseInfo=api.Query(adapter.Handle,0,HeaderSize+(int)chainCount*BaseStride,0);
        extended=api.Query(adapter.Handle,0,HeaderSize+(int)chainCount*ExtendedStride,0);
       }catch(Exception ex){layoutError=ex.Message;}
      }
      try {if(layoutError!=null)throw new Exception(layoutError);Decode(r,ids,baseInfo,extended,index,chainCount);}
      catch(Exception ex){r.Status="UnsupportedOrFailed";r.Error=ex.Message;r.ASICSerial=null;}
     }
    }
    var seen=new Dictionary<string,List<GpuResult>>(StringComparer.OrdinalIgnoreCase);
    foreach(var r in result.Devices)if(r.ASICSerial!=null){if(!seen.ContainsKey(r.ASICSerial))seen.Add(r.ASICSerial,new List<GpuResult>());seen[r.ASICSerial].Add(r);}
    foreach(var group in seen.Values)if(group.Count>1)foreach(var r in group){r.DuplicateSerialInScan=true;r.Interpretation+=" The same value appeared in multiple scan entries; these may be aliases or shared values. Do not treat it as distinguishing those entries.";}
    return result;
   }finally{foreach(var adapter in adapters)api.Close(adapter.Handle);}
  }
 }
}
'@
}
$scan=[AmdAsicReaderV2.Reader]::Run([AmdAsicReaderV2.NativeApi]::new())
$result=[ordered]@{
 CollectedUTC=[DateTime]::UtcNow.ToString('o')
 ReaderVersion=$scan.ReaderVersion
 Method='Read-only D3DKMTQueryAdapterInfo; enumerates AMD physical GPUs, validates private-data checksum and independent PCI IDs'
 LogicalAdapterCount=$scan.LogicalAdapterCount
 SkippedNonAMDCount=$scan.SkippedNonAMDCount
 Devices=@($scan.Devices.ToArray())
 EnumerationErrors=@($scan.EnumerationErrors.ToArray())
}
$result | ConvertTo-Json -Depth 6 | Set-Content -LiteralPath $OutputPath -Encoding UTF8
if($result.Devices.Count){$result.Devices | Format-Table AdapterIndex,PhysicalAdapterIndex,AdapterName,PCIAddress,DeviceID,ASICSerial,Status,DuplicateSerialInScan -AutoSize}
else{Write-Host 'No AMD GPU results. See EnumerationErrors in the JSON report.'}
foreach($gpu in $result.Devices){if($gpu.Error){Write-Warning ("Adapter {0}, physical GPU {1}: {2}" -f $gpu.AdapterIndex,$gpu.PhysicalAdapterIndex,$gpu.Error)}}
foreach($errorText in $result.EnumerationErrors){Write-Warning $errorText}
Write-Host ("Saved report: {0}" -f $OutputPath)

```
