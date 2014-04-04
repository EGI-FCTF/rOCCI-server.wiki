= Introduction =

'''<span style="color: red;">This Guide is just being created. It is not ready for use!</span>'''

[http://occi-wg.org/ OCCI] (the [http://occi-wg.org/ Open Cloud Computing Interface]) is a standard by the [http://www.ogf.org/ Open Grid Forum], specifying a protocol and API to perform various remote management tasks in clouds. The rOCCI-server extends cloud managers, which are not OCCI-compliant natively, with its own OCCI interface. It is based on the rOCCI (Ruby OCCI) Framework.

== Architecture ==

In a typical installation, shown in Figure&nbsp;1, the rOCCI-server is accessed through the Apache HTTP Server. Since the OpenNebula backend is the flagship of rOCCI-server backend development, you will typically find it paired with the OpenNebula Cloud Manager.

{|
|[[img/rOCCI-server-ecosystem.png|alt=rOCCI-server in a typical setup]]<BR>
'''Fig.&nbsp;1:''' rOCCI-server in a typical setup
|The following differences from Figure&nbsp;1, which shows a typical set-up as envisioned by rOCCI-server developers, may appear in production if the site so prefers:
# The HTTP server and the Cloud Manager may be located on '''separate machines'''. In that case, the rOCCI-server is installed with the HTTP server.
# A '''different HTTP server''' can be used. [http://nginx.org/ NGiNX] is explicitly supported (including passenger). However, Apache is recommended as it provides SSL.
# A '''different cloud manager''' can be used. This requires a corresponding backend. Note that at the time of this writing (Spring 2014) only the OpenNebula backend is available, but several others are in preparation.
|}

For reference, you may also see Figure&nbsp;2, showing the essentials of rOCCI-server's internal structure. Understanding the architecture at that depth is not necessary for administration, but can be useful in case troubleshooting is required.

{|
|[[img/rOCCI-server-Internals_500.png|alt=rOCCI-server Internals]]<BR>
'''Fig.&nbsp;2:''' rOCCI-server Internals
| The tasks of the individual components are mostly obvious. Still here are a few notes to clarify
* '''Rack middleware''' components wrap around the core of the application to act upon / augment the passing request and response data.
* In the '''MVC setup''' (Model / View / Controller), the Model is used to access CMF rather than traditional data storage, but apart from that, it acts similarly to other applications.
* Methods provided by the '''Backend APIs''' map 1:1 on requests defined by the OCCI standard, which simplifies the model greatly.
|}

=== Deployment Scenarios ===

The rOCCI-server was designed with 1:1 deployment in mind, i.e., one rOCCI-server instance per cloud manager. It is also possible to use multiple rOCCI-server instances to access a single cloud manager. However, it is '''impossible''' to use a single rOCCI-server to access multiple cloud managers, even should they all be running the same application &ndash; see Figure&nbsp;3.

{|
|[[img/rOCCI-multiples_800.png|alt=Supported deployment scenarios]]<BR>
'''Fig.&nbsp;3:''' Supported / unsupported deployment scenarios
|}

Unless there is specific reason to do otherwise, install rOCCI-server instances with your cloud managers 1:1. Collocation is mildly recommended, but by no means necessary.
