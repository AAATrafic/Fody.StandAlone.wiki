Welcome to the Fody.StandAlone wiki!

You can use Fody.StandAlone in a post build event to weave thirdparty assembly as shown in the ThirdPartyWrapper.sln sample.

Postbuild event sample : 

"$(SolutionDir)Binaries\Fody.StandAlone.exe" -f "$(ProjectDir)FodyWeavers.xml" -t "$(TargetDir)AssemblyToInstrument.dll" -r "C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5.2\System.dll"