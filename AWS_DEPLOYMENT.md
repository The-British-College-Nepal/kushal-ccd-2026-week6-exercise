# Week 6 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `ServiceCalc` to **AWS Elastic Beanstalk (.NET 8 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Kushal Timalsena
- **Student ID:** 7576188
- **AWS Region:** ap-southeast-2
- **Elastic Beanstalk URL:** http://wcf-calc-7576188-env.eba-h5cjivbm.ap-southeast-2.elasticbeanstalk.com
- **WSDL Endpoint Tested:** http://wcf-calc-7576188-env.eba-h5cjivbm.ap-southeast-2.elasticbeanstalk.com/Service1.svc?wsdl
- **Cleanup Confirmed (EB Environment Terminated):** Yes (terminated `wcf-calc-7576188-env` / `e-p9ep4ayfhr` and deleted application `wcf-calc-7576188`)

## Reflection & Observations
1. **Health Checks via `wwwroot/default.html`:** Elastic Beanstalk's load balancer and enhanced health agent periodically send `GET /` probes to check instance health. Because CoreWCF only serves SOAP requests on `/Service1.svc`, `Program.cs` configures `UseDefaultFiles` (`default.html`) and `UseStaticFiles` so `GET /` returns `HTTP 200 OK` (750 bytes HTML via nginx), keeping the environment health `Green (Ok)`.
2. **Live `ClientCalc` Output Against AWS Elastic Beanstalk:**
   ```text
   Calling http://wcf-calc-7576188-env.eba-h5cjivbm.ap-southeast-2.elasticbeanstalk.com/Service1.svc ...
   Add(9, 2)      = 11
   Subtract(9, 2) = 7
   Multiply(9, 2) = 18
   Divide(9, 2)   = 4.5
   Power(9, 2)    = 81
   SquareRoot(9)   = 3
   ```
   All 6 WCF operations (`Add`, `Subtract`, `Multiply`, `Divide`, `Power`, `SquareRoot`) were also confirmed in the live WSDL contract with `<soap:address location="http://wcf-calc-7576188-env.eba-h5cjivbm.ap-southeast-2.elasticbeanstalk.com/Service1.svc" />`.
3. **Cross-Platform `.NET 8 + CoreWCF` vs. Legacy `.NET Framework 4.8`:** Legacy `.NET Framework 4.8` WCF is Windows-only, requires IIS and Visual Studio (plus the Windows AWS Toolkit), and incurs higher Windows EC2 licensing/resource overhead. Cross-platform `.NET 8 + CoreWCF` builds, tests, and runs identically on macOS (Apple Silicon), Linux, and Windows via the `dotnet` CLI, deploys to lightweight Amazon Linux 2023 Elastic Beanstalk instances (`t3.micro`), and integrates directly with Linux GitHub Actions CI runners while preserving full WCF `[ServiceContract]`/`[OperationContract]`, SOAP, and WSDL compatibility.
4. **Packaging & Deployment Notes:** Two practical issues were handled: (a) on macOS, AirPlay Receiver (`ControlCenter`) binds port `5000`, so local smoke testing used `ASPNETCORE_URLS=http://localhost:5050` while keeping `ServiceCalc/Procfile` unchanged on `0.0.0.0:5000` for Elastic Beanstalk's nginx proxy; (b) `servicecalc-eb.zip` had to be zipped from inside `publish/` so `Procfile`, `ServiceCalc.dll`, and `wwwroot/default.html` sit at the archive root (verified with `unzip -l`).
5. **Importance of Terminating Elastic Beanstalk Environments:** Leaving an Elastic Beanstalk environment running keeps its underlying EC2 instance (`t3.micro`), EBS volume, and public IPv4 address active 24/7, consuming AWS Free Tier hours and incurring ongoing hourly charges once Free Tier limits are exceeded; terminating unused lab environments eliminates idle cost and reduces exposed attack surface.
