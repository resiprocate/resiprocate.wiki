ReSIProcate is an object oriented SIP interface and stack implemented in
C++. The reSIProcate approach emphasizes consistency, type safety, and ease of
use. 

A central component of any SIP service is handling of SIP messages and their
parts. A SIP message consists of headers, request/status line, and body.

## Headers

Headers are accessed from messages with the header method. The header method is
overloaded so that its return value is appopriate for each type of header. The
actual header method is determined by the header type token passed to the
overloaded header method.

### Header Access Tokens
Each header type defined in RFC3261 has a corresponding header access token. For
example, the header access tokens for To and From headers are h_To and
h_From. The rule for determing the header access token from a header as named in
RFC3261 is to remove all dashes from the header name and prefix the result with
"h_". For example, "Content-Disposition" becomes h_ContentDisposition.

Given an existing message, fetching the To header is simply:

    const NameAddr& to = message->header(h_To);

### Well-formedness check
Each header-field-value type has a function that may be used to determine whether or not it is well-formed.

    if(message->header(h_To).isWellFormed()) 
    {
       // Do stuff with the header`
    }

Right now, isWellFormed() is minimally picky; it will only return false if the header-field-value is unparsable. It does not report the presence of forbidden characters, unless their presence makes it impossible to parse the header. No method exists to carry out a full, pedantic syntax check on a header-field-value. This functionality may be added in the future.

### Accessor/Setters

The header methods are both accessors and setters. Accessing a header that isn't
in the message creates the header in a default state if the message is non-const.

To set an empty message's To header:

    SipMessage message;
    // displayName and uri are accessor/setter methods on NameAddr, the storage class
    // for To headers.
    message.header(h_To).displayName() = "Speedy Shannon";
    message.header(h_To).uri() = Uri("speedy@home.com");

Please note: If a header is malformed, and it has not yet been parsed, these accessors/setters will throw a ParseBuffer::Exception!

### Existence Check

The header methods are used also to access existing headers. If you want to make
sure that you are accessing an existing header and are not creating a default
header, use the exists method. The exists method is overloaded with the same
access tokens.

    SipMessage* message;
    if (!message->exists(h_To))
    {
       // complain bitterly
       ...
    }
    else
    {
       NameAddr& to = message->header(h_To);
       ...
    }

### Const Access

However, if the message variable is declared const, the header methods will not
create a default instance of a missing header, but will throw
SipMessage::Exception. This is a typical mode when working with incoming
messages.

    try
    {
       const SipMessage* message;
       To::Type& to = message->header(h_To);
       ...
    }
    catch (SipMessage::Exception e)
    {
       // complain bitterly
       ...
    }

### Remove

The remove method is also overloaded for the access tokens. Removing a header
that does not exist is a no-op.

    SipMessage* message = ...;
    message->remove(h_RecordRoutes);

### Single Instance
Each header type is either a single instance or multiple instance. For example,
the header type To is single instance while the header type Record-Route is
multiple instance. The return types differ accordingly. 

### Multiple Instance

Multiple instance headers are accessed through a collection of the
appropriate header type. As a programming hint, access tokens for
multiple headers are pluralized.

Similarly, the collection of each header type is named the pluralized
header type. Below is an example accessing a collection of NameAddr
instances.

    NameAddrs& rr = message.header(h_RecordRoutes);

The collection of header values can be iterated in the usual stl like fashion.

    for (NameAddrs::iterator i = rr.begin(); i != rr.end(); ++i)
    {
       NameAddr& r = *i;
       ...
    }

All collections of header values support begin, end, empty, size, front, back,
push_back, push_front, reverse, and clear. Each collection is specific to the
header type so no casting is necessary.

 NameAddr na;
 na.displayName() = "Alice";
 na.uri() = Uri("sip:alice@company.com");
 rr.push_back(na);

=== Request/Status Line ===

The request/status lines are special cases of headers. They are
accessed by the header method with the header type tokens
h_RequestLine and h_StatusLine. A message may have one or the other of
these headers but never both. To determine if a message has a Request
Line, use:

 if (message->isRequest())
 {
    ...
 }

Similarly for Status Line:

 if (message->isResponse())
 {
    ...
 }

Note that a newly created message has neither a request or status line. The
application must add one or the other for the message to be well formed.

== Body == 

A message body is accessed with the getContents method. The retured
value is of type Contents*, an abstract type. The return value must be
cast (dynamic_cast is recommended for runtime type safety) to be
used. The content type of a message can be determined by examining the
Content-Type header of the message. 

New message contents are created by instantiating an instance of a
type derived from Contents. For example, SdpContents. A variety of
content types are currently supported, including mulitpart, signed,
and Pkcs7. New content types can be created either inside or outside
of the reSIP library (see Creating a New Contents Type).

Setting the contents of a message takes care of setting the Content-Type and
Content-Length of the message.

 Pkcs7* pres = new Pkcs7();
 ...
 message->setContents(pres);

Alternatively, pass the newly created contents as an auto_ptr and avoid the copy:

 std::auto_ptr<Contents> pres(new Pkcs7());
 ...
 message->setContents(pres);

Recursive multipart contents are supported.

== Header Types ==

Every RFC 3261 header has a corresponding access token. However, many
of the headers have identical form. For example. The To and From
header values both consist of a display name and a URI. The To and
From headers are managed programmatically as NameAddr instances. The
class that manages each header type is responsible for parsing header
text, providing storage and access during the life of the message, and
serializing the header value to text for transmission.

The table below shows the reSIP types for each of the built in RFC
headers currently supported by reSIP. The reSIP type is the return
type of a SipMessage header call with the access token as its
argument. Plural values mean that the return value is a collection of the 
type indicated by the singular. The plural type exists in reSIP and is an
STL like container.

<table border="1" cellspacing="0">
<th>RFC Name</th><th>reSIP Access Token</th><th>reSIP Type</th>
<tr><td>Accept</td><td>h_Accepts</td><td>[[#Mime|Mime]]s</td>
<tr><td>Accept-Contact</td><td>h_AcceptContacts</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>Accept-Encoding</td><td>h_AcceptEncodings</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Accept-Language</td><td>h_AcceptLanguages</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Alert-Info</td><td>h_AlertInfos</td><td>[[#GenericUri|GenericUri]]s</tr>
<tr><td>Allow</td><td>h_Allows</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Allow-Events</td><td>h_AllowEvents</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Answer-Mode</td><td>h_AnswerMode</td><td>[[#Token|Token]]</tr>
<tr><td>Authentication-Info</td><td>h_AuthenticationInfos</td><td>[[#Auth|Auth]]s</td></tr>
<tr><td>Authorization</td><td>h_Authorizations</td><td>[[#Auth|Auth]]s</td></tr>
<tr><td>Call-ID</td><td>h_CallID</td><td>[[#CallId|CallId]]</td></tr>
<tr><td>Call-Info</td><td>h_CallInfos</td><td>[[#GenericUri|GenericUri]]s</tr>
<tr><td>Contact</td><td>h_Contacts</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>Content-Disposition</td><td>h_ContentDisposition</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Content-Encoding</td><td>h_ContentEncoding</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Content-ID</td><td>h_ContentId</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Content-Language</td><td>h_ContentLanguages</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Content-Length</td><td>h_ContentLength</td><td>[[#UInt32Category|UInt32Category]]</td></tr>
<tr><td>Content-Type</td><td>h_ContentType</td><td>[[#Mime|Mime]]</td></tr>
<tr><td>Content-Transfer-Encoding</td><td>h_ContentTransferEncoding</td><td>[[#StringCategory|StringCategory]]</td></tr>
<tr><td>CSeq</td><td>h_CSeq</td><td>[[#CSeqCategory|CSeqCategory]]</td></tr>
<tr><td>Date</td><td>h_Date</td><td>[[#DateCategory|DateCategory]]</td></tr>
<tr><td>Error-Info</td><td>h_ErrorInfos</td><td>[[#GenericUri|GenericUri]]s</td></tr>
<tr><td>Event</td><td>h_Event</td><td>[[#Token|Token]]</td></tr>
<tr><td>Expires</td><td>h_Expires</td><td>[[#ExpiresCategory|ExpiresCategory]]</td></tr>
<tr><td>Flow-Timer</td><td>h_FlowTimer</td><td>[[#UInt32Category|UInt32Category]] </tr>
<tr><td>From</td><td>h_From</td><td>[[#NameAddr|NameAddr]]</td></tr>
<tr><td>History-Info</td><td>h_HistoryInfos</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>Identity</td><td>h_Identity</td><td>[[#StringCategory|StringCategory]]</td></tr>
<tr><td>Identity-Info</td><td>h_IdentityInfo</td><td>[[#GenericUri|GenericUri]]</td></tr>
<tr><td>In-ReplyTo</td><td>h_InReplyTo</td><td>[[#CallId|CallId]]</td></tr>
<tr><td>Join</td><td>h_Join</td><td>[[#CallId|CallId]]</td></tr>
<tr><td>Max-Forwards</td><td>h_MaxForwards</td><td>[[#UInt32Category|UInt32Category]]</td></tr>
<tr><td>MIME-Version</td><td>h_MIMEVersion</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Min-Expires</td><td>h_MinExpires</td><td>[[#UInt32Category|UInt32Category]]</td></tr>
<tr><td>Min-SE</td><td>h_MinSE</td><td>[[#ExpiresCategory|ExpiresCategory]]</td></tr>
<tr><td>Organization</td><td>h_Organization</td><td>[[#StringCategory|StringCategory]]</td></tr>
<tr><td>P-Asserted-Identity</td><td>h_PAssertedIdentitys</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>P-Associated-URI</td><td>h_PAssociatedUris</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>P-Called-Party-ID</td><td>h_PCalledPartyId</td><td>[[#NameAddr|NameAddr]]</td></tr>
<tr><td>P-Preferred-Identity</td><td>h_PPreferredIdentitys</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>P-Media-Autorization</td><td>h_PMediaAuthorization</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Path</td><td>h_Paths</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>Priority</td><td>h_Priority</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Priv-Answer-Mode</td><td>h_PrivAnswerMode</td><td>[[#Token|Token]]</tr>
<tr><td>Privacy</td><td>h_Privacys</td><td>[[#PrivacyCategory|PrivacyCategory]]s</td></tr>
<tr><td>Proxy-Authenticate</td><td>h_ProxyAuthenticates</td><td>[[#Auth|Auth]]s</td></tr>
<tr><td>Proxy-Authorization</td><td>h_ProxyAuthorizations</td><td>[[#Auth|Auth]]s</tr>
<tr><td>Proxy-Require</td><td>h_ProxyRequires</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Reason</td><td>h_Reasons</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Record-Route</td><td>h_RecordRoutes</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>Refer-Sub</td><td>h_ReferSub</td><td>[[#Token|Token]]</tr>
<tr><td>Refer-To</td><td>h_ReferTo</td><td>[[#NameAddr|NameAddr]]</td></tr>
<tr><td>Referred-By</td><td>h_ReferredBy</td><td>[[#NameAddr|NameAddr]]</td></tr>
<tr><td>Reject-Contact</td><td>h_RejectContacts</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>Remote-Party-ID</td><td>h_RemotePartyIds</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>Replaces</td><td>h_Replaces</td><td>[[#CallId|CallId]]</td></tr>
<tr><td>Reply-To</td><td>h_ReplyTo</td><td>[[#NameAddr|NameAddr]]</td></tr>
<tr><td>Request-Disposition</td><td>h_RequestDisposition</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Require</td><td>h_Requires</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Retry-After</td><td>h_RetryAfter</td><td>[[#UInt32Category|UInt32Category]]</td></tr>
<tr><td>RSeq</td><td>h_RSeq</td><td>[[#UInt32Category|UInt32Category]]</td></tr>
<tr><td>RAck</td><td>h_RAck</td><td>[[#RAckCategory|RAckCategory]]</td></tr>
<tr><td>Route</td><td>h_Routes</td><td>[[#NameAddr|NameAddr]]s</tr>
<tr><td>Security-Client</td><td>h_SecurityClient</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Security-Server</td><td>h_SecurityServer</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Security-Verify</td><td>h_SecurityVerify</td><td>[[#Token|Token]]s</td></tr>
<tr><td>Server</td><td>h_Server</td><td>[[#StringCategory|StringCategory]]</td></tr>
<tr><td>Service-Route</td><td>h_ServiceRoutes</td><td>[[#NameAddr|NameAddr]]s</td></tr>
<tr><td>Session-Expires</td><td>h_SessionExpires</td><td>[[#ExpiresCategory|ExpiresCategory]]</td></tr>
<tr><td>SIP-ETag</td><td>h_SIPETag</td><td>[[#Token|Token]]</tr>
<tr><td>SIP-If-Match</td><td>h_SIPIfMatch</td><td>[[#Token|Token]]</tr>
<tr><td>Subject</td><td>h_Subject</td><td>[[#StringCategory|StringCategory]]</td></tr>
<tr><td>Subscription-State</td><td>h_SubscriptionState</td><td>[[#Token|Token]]</tr>
<tr><td>Supported</td><td>h_Supporteds</td><td>[[#Token|Token]]s</tr>
<tr><td>Target-Dialog</td><td>h_TagetDialog</td><td>[[#CallId|CallId]]</td></tr>
<tr><td>Timestamp</td><td>h_Timestamp</td><td>[[#StringCategory|StringCategory]]</td></tr>
<tr><td>To</td><td>h_To</td><td>[[#NameAddr|NameAddr]]</td></tr>
<tr><td>Unsupported</td><td>h_Unsupporteds</td><td>[[#Token|Token]]s</td></tr>
<tr><td>User-Agent</td><td>h_UserAgent</td><td>[[#StringCategory|StringCategory]]</td></tr>
<tr><td>Via</td><td>h_Vias</td><td>[[#Via|Via]]s</td></tr>
<tr><td>Warning</td><td>h_Warnings</td><td>[[#WarningCategoy|WarningCategories]]</td></tr>
<tr><td>WWW-Authenticate</td><td>h_WWWAuthenticates</td><td>[[#Auth|Auth]]s</td></tr>
</table>

The following table lists each of the reSIP types for managing headers. A
complete list of accessors is included for each type. Recall that many headers
are multi-valued; the return type in the multi-valued cases must be iterated to
get to the types shown. Multi-values headers are identified with ''multi-valued''.

=== RequestLine ===
  RFC name: 
    Request-Line
  Description:
    The first line of a request message. Does not correspond to a header proper
    but is accessed with the header interface in reSIP.
  Example:
    INVITE sip:bob@biloxi.com SIP/2.0
  Parts:
     RFC Name          accessor            reSIP type      settable
     --------------------------------------------------------------
     Request-URI       uri()               Uri             yes
     Method            getMethod()         MethodTypes     yes
     Method            unknownMethodName() Data            yes
     SIP-Version       getSipVersion()     Data            no

RFC Headers: <none>

=== StatusLine ===
  RFC name: 
    Status-Line
  Description:
    The first line of a response message. Does not correspond to a header proper
    but is accessed with the header interface in reSIP.
  Example:
    SIP/2.0 200 OK
  Parts:
     RFC Name          accessor            reSIP type      settable
     --------------------------------------------------------------
     Status-Code       statusCode()        int             yes
     SIP-Version       getSipVersion()     Data            no
     Reason-Phrase     reason()            Data            yes

RFC Headers: <none>

=== Auth ===
  RFC name: 
     challenge
  Description:
    Identifies the authentication scheme in a challenge response.
  Example:
    Digest-Authenticate: username="Alice", realm="atlanta.com",
                         nonce="84a4cc6f3082121f32b42a2187831a9e",
                         response="7587245234b3434cc3412213e5f113a5432"
  Parts:
     RFC Name          accessor        reSIP type      settable
     ----------------------------------------------------------
     auth-scheme       scheme()        Data            yes

RFC Headers:
* Authentication-Info
* Authorization ''multi-valued''
* Proxy-Authenticate ''multi-valued''
* Proxy-Authorization ''multi-valued''
* WWW-Authenticate ''multi-valued''

Note that the parameters to the Auth type are comma separated. reSIP correctly
interprets the commas as separating parameters and not header values.

=== CSeqCategory ===
  RFC name:
    CSeq
  Description:
    Places the message in sequence in the call.
  Example:
    CSeq: 314159 INVITE
  Parts:
    RFC Name          accessor            reSIP type      settable
    --------------------------------------------------------------
                      sequence()          int             yes
    Method            method()            MethodTypes     yes
                      unknownMethodName() Data            no

RFC Headers:
* CSeq

=== CallId ===
  RFC name:
    Call-ID
  Description:
    Uniquely identifies the call.
  Example:
    Call-ID: a84b4c76e66710@pc33.atlanta.com
  Parts:
    RFC Name          accessor        reSIP type      settable
    ----------------------------------------------------------
                      value()         Data            yes
RFC Headers:
* Call-ID
Note: C++ type synonym for CallID

=== DateCategory ===
  RFC name:
    SIP-date
  Description:
    Human readable date string.
  Example:
    Date: Sat, 13 Nov 2010 23:29:00 GMT
  Parts:
    RFC Name          accessor        reSIP type      settable
    ----------------------------------------------------------
    wkday             dayOfWeek()     DayOfWeek       yes
    date1
                      dayOfMonth      int             yes
                      month()         int             yes
                      year()          int             yes
    time
                      hour()          int             yes
                      minute()        int             yes
                      second()        int             yes

RFC Headers:
* Date

=== GenericUri ===
  RFC name:
    absoluteURI
  Description:
    Non-structured human readable URI.
  Example:
    Alert-Info: <nowiki><http://www.example.com/sounds/moo.wav></nowiki>
  Parts:
    RFC Name          accessor        reSIP type      settable
    ----------------------------------------------------------
                      uri()           Data            yes

RFC Headers:
* Alert-Info
* Call-Info
* Error-Info

=== ExpiresCategory ===
  RFC name: expires
 
  Description:
    Seconds to expiration.
  Example:
    Expires: 5
  Parts:
    RFC Name          accessor        reSIP type      settable
    ----------------------------------------------------------
                      value()         int             yes

RFC Headers:
* Expires

=== Mime ===
  RFC name:
    media-type
  Description:
    Mime type and sub-type.
  Example:
    Content-Type: application/sdp
  Parts:
    RFC Name          accessor        reSIP type      settable
    ----------------------------------------------------------
    m-type            type()          Data            yes
    m-subtype         subType()       Data            yes

RFC Headers:
* Accept ''multi-valued''
* Content-Type

=== NameAddr ===     
  RFC name:
    name-addr
  Description:
    URI and display name.
  Example:
    To: Bob <sip:bob@biloxi.com>
  Parts:
    RFC Name          accessor        reSIP type      settable
    ----------------------------------------------------------
    display-name      displayName()   Data            yes
    addr-spec         uri()           Uri             yes

RFC Headers:
* Contact ''multi-valued''
* From
* Record-Route ''multi-valued''
* Refer-To
* Referred-By
* Reply-To
* Route ''multi-valued''
* To

=== StringCategory  ===
  RFC name:
    TEXT-UTF8-TRIM
  Description:
    Unstructured human readable text.
  Example:
    Organization: Boxes by Bob
  Parts:
    RFC Name          accessor        reSIP type      settable
    ----------------------------------------------------------
                      value()         Data            yes

RFC Headers:
* Content-Transfer-Encoding
* Organization
* Server
* Subject
* User-Agent
* Timestamp
* [[#Extension Header|Extension Header]] ''multi-valued''

=== Token ===
  RFC name:
    token
  Description:
    A word.
  Example:
    Accept-Encoding: gzip
  Parts:
    RFC Name          accessor        reSIP type      settable
    ----------------------------------------------------------
                      value()         Data            yes

RFC Headers:
* Accept-Encoding ''multi-valued''
* Accept-Language ''multi-valued''
* Allow multi-valued
* Allow-Events ''multi-valued''
* Content-Disposition
* Content-Encoding
* Content-Language ''multi-valued''
* Event
* Mime-Version
* Priority
* Proxy-Require ''multi-valued''
* Require ''multi-valued''
* Security-Client ''multi-valued''
* Security-Server ''multi-valued''
* Security-Verify ''multi-valued''
* Subscription-State ''multi-valued''
* Supported ''multi-valued''
* Unsupported ''multi-valued''

=== UInt32Category ===
  RFC name:
    1*DIGIT
  Description:
    An integer.
  Example:
    Max-Forwards: 70
  Parts:
    RFC Name          accessor        reSIP type      settable
    ----------------------------------------------------------
                      value()         int             yes
    comment           comment()       Data            yes

RFC Headers:
* Content-Length ''does not permit (comment) but reSIP does''
* Max-Forwards   ''does not permit (comment) but reSIP does''
* Min-Expires    ''does not permit (comment) but reSIP does''
* Retry-After

=== Via ===
  RFC name:
    via-parm
  Description:
    Via entry.
  Example:
    Via: SIP/2.0/UDP pc33.atlanta.com;branch=z9hG4bK776asdhds
  Parts:
    RFC Name          accessor          reSIP type      settable
    ------------------------------------------------------------
    protocol-name     protocolName()    Data            yes
    protocol-version  protocolVersion() Data            yes
    transport         transport()       Data            yes
    host              sentHost()        Data            yes
    port              sentPort()        int             yes

RFC RFC Headers:
* Via (multi-valued)

=== WarningCategory ===
  RFC name:
    warning-value
  Description:
 
  Example:
 
  Parts:
    RFC Name          accessor      reSIP type      settable
    --------------------------------------------------------
    warn-code         code()        int             yes
    warn-agent        hostname()    Data            yes
    warn-text         text()        Data            yes

RFC Headers:
* Warning ''multi-valued''

== Parameters ==

Parameters are accessed from headers. The syntax is similar to header access.
Like headers, there is an overloaded accessor method. For parameters, this
method is <code>param</code>. The argument to <code>param</code> is a parameter
type token indicating the parameter to be accessed. The parameter type
token always begins with "p_" and the rest is camelCase starting with a
lowercase.

For example:
 const Data& tag = msg->header(h_To).param(p_tag);

Like headers, there is also an overloaded <code>exists</code> method and
an overloaded <code>remove</code> method. For both methods, the argument is 
again the parameter type token.

According to the grammar, each header has a set of acceptable parameters. Some
headers accept no parameters. reSIP makes a simplifying assumption; all headers
can have all parameters. While it is the goal of reSIP that every legal SIP
message be parseable, reSIP does not strictly enforce production of legal
SIP. In practice, correct usage will result in legal SIP, but it is not very
difficult to use reSIP to produce a problematic message. Take home lesson -- the
reSIP programmer must take responsibilty when adding parameters to a header.

A corollary to this simplifying assumption is that the form of a parameter is
independent of the header it appears in. A ttl parameter must always be followed
by an integer even when used in a header that does not specify the syntax for
a ttl parameter. (!dlb! potential compatibility issue)

Parameters, like headers, corresponds to a small set of classes that manage
parsing, accesing, and serializing to text.

<table border="1" cellspacing="0">
<th>RFC name</th><th>reSIP access token</th><th>reSIP type</th>
<tr><td>+sip.instance</td><td>p_Instance</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>access-type</td><td>p_accessType</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>actor</td><td>p_actor</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>algorithm</td><td>p_algorithm</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>app-id</td><td>p_appId</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>application</td><td>p_application</td><td>[[#ExistsParameter|ExistsParameter]]</td></tr>
<tr><td>boundary</td><td>p_boundary</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>branch</td><td>p_branch</td><td>[[#BranchParameter|BranchParameter]]</td></tr>
<tr><td>charset</td><td>p_charset</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>cnonce</td><td>p_cnonce</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>comp</td><td>p_comp</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>control</td><td>p_control</td><td>[[#ExistsParameter|ExistsParameter]]</td></tr>
<tr><td>d-alg</td><td>p_dAlg</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>d-qop</td><td>p_dQop</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>d-ver</td><td>p_dVer</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>data</td><td>p_data</td><td>[[#ExistsParameter|ExistsParameter]]</td></tr>
<tr><td>description</td><td>p_description</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>directory</td><td>p_directory</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>document</td><td>p_document</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>domain</td><td>p_domain</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>duration</td><td>p_duration</td><td>[[#UInt32Parameter|UInt32Parameter]]</td></tr>
<tr><td>early-only</td><td>p_earlyOnly</td><td>[[#ExistsParameter|ExistsParameter]]</td></tr>
<tr><td>effective-by</td><td>p_effectiveBy</td><td>[[#UInt32Parameter|UInt32Parameter]]</td></tr>
<tr><td>events</td><td>p_events</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>expiration</td><td>p_expiration</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>expires</td><td>p_expires</td><td>[[#UInt32Parameter|UInt32Parameter]]</td></tr>
<tr><td>ext</td><td>p_extension</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>extensions</td><td>p_extensions</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td><tr>
<tr><td>filename</td><td>p_filename</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>from-tag</td><td>p_fromTag</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>gr</td><td>p_gr</td><td>[[#ExistsOrDataParameter|ExistsOrDataParameter]]</td></tr>
<tr><td>handling</td><td>p_handling</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>id</td><td>p_id</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>isfocus</td><td>p_isfocus</td><td>[[#ExistsParameter|ExistsParameter]]</td></tr>
<tr><td>language</td><td>p_language</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td><tr>
<tr><td>lr</td><td>p_lr</td><td>[[#ExistsParameter|ExistsParameter]]</td></tr>
<tr><td>maddr</td><td>p_maddr</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>method</td><td>p_method</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>methods</td><td>p_methods</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>micalg</td><td>p_micalg</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>mobility</td><td>p_mobility</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>mode</td><td>p_mode</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>model</td><td>p_model</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>name</td><td>p_name</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>nc</td><td>p_nc</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>network-user</td><td>p_networkUser</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>nonce</td><td>p_nonce</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>ob</td><td>p_ob</td><td>[[#ExistsParameter|ExistsParameter]]</td></tr>
<tr><td>opaque</td><td>p_opaque</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>permission</td><td>p_permission</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>priority</td><td>p_priority</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>profile-type</td><td>p_profileType</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>protocol</td><td>p_protocol</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>pub-gruu</td><td>p_pubGruu</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>purpose</td><td>p_purpose</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>q</td><td>p_q</td><td>[[#QValueParameter|QValueParameter]]</td></tr>
<tr><td>qop</td><td>p_qop</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>realm</td><td>p_realm</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>reason</td><td>p_reason</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>received</td><td>p_received</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>refresher</td><td>p_refresher</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>reg-id</td><td>p_regid</td><td>[[#UInt32Parameter|UInt32Parameter]]</td></tr>
<tr><td>response</td><td>p_response</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>retry-after</td><td>p_retryAfter</td><td>[[#UInt32Parameter|UInt32Parameter]]</td></tr>
<tr><td>rinstance</td><td>p_rinstance</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>rport</td><td>p_rport</td><td>[[#RportParameter|RportParameter]]</td></tr>
<tr><td>schemes</td><td>p_schemes</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>server</td><td>p_server</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>sigcomp-id</td><td>p_sigcompId</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>site</td><td>p_site</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>size</td><td>p_size</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>smime-type</td><td>p_smimeType</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>stale</td><td>p_stale</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>tag</td><td>p_tag</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>temp-gruu</td><td>p_tempGruu</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>text</td><td>p_text</td><td>[[#ExistsOrDataParameter|ExistsOrDataParameter]]</td></tr>
<tr><td>to-tag</td><td>p_toTag</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>transport</td><td>p_transport</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>ttl</td><td>p_ttl</td><td>[[#UInt32Parameter|UInt32Parameter]]</td></tr>
<tr><td>type</td><td>p_type</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td><tr>
<tr><td>uri</td><td>p_uri</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>url</td><td>p_url</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>user</td><td>p_user</td><td>[[#DataParameter|DataParameter]]</td></tr>
<tr><td>username</td><td>p_username</td><td>[[#DataParameter|DataParameter]] or [[#QuotedDataParameter|QuotedDataParameter]]</td><tr>
<tr><td>vendor</td><td>p_vendor</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>version</td><td>p_version</td><td>[[#QuotedDataParameter|QuotedDataParameter]]</td></tr>
<tr><td>video</td><td>p_video</td><td>[[#ExistsParameter|ExistsParameter]]</td></tr>
</table>

=== BranchParameter ===
  RFC name:
    
  Description:
    May have RFC 3261 marker, may have reSIP specific data, may have client
    data.
  Example:
    Via: SIP/2.0/UDP pc33.atlanta.com;branch=z9hG4bK776asdhds
  Parts:
    accessor                    reSIP type      settable
    ----------------------------------------------------
    hasMagicCookie()            bool            no
    getTransactionId()          Data            no
    incrementTransportSequence  void            no
    reset(const Data&)          void            yes
    clientData()                Data            yes
 
RCF Parameters:
* branch

=== DataParameter ===
  RFC name:
    token
  Description:
    Quoted or unquoted. Unquoted must be single word.
  Example:
    Via: SIP/2.0/UDP pc33.atlanta.com;branch=z9hG4bK776asdhds
  Parts:
    accessor                reSIP type      settable
    ------------------------------------------------
    value()                 Data            yes
    isQuoted()              bool            no
    setQuoted(bool)         void            yes

RFC parameters:
* access-type
* algorithm
* boundary
* charset
* comp
* d-alg
* d-qop
* directory
* filename
* from-tag
* handling
* id
* maddr
* method
* micalg
* mode
* name
* nc
* permission
* purpose
* reason
* received
* require
* rinstance
* server
* site
* size
* smime-type
* stale
* tag
* to-tag
* transport
* user
* extension
* username
* refresher
* profile-type
* document
* app-id
* network-user
* qop

=== ExistsOrDataParameter ===
  RFC name:
 
  Description:
    Either has no value; and is not followed by "=" or 
    contains a Data token Quoted or unquoted. Unquoted must be single word.
  Example:
    Reason: SIP ;cause=200 ;text="Call completed elsewhere"
  Parts:
    accessor                reSIP type      settable
    ------------------------------------------------
    value()                 Data            yes
    isQuoted()              bool            no
    setQuoted(bool)         void            yes

RFC parameters:
* text
* gr

=== ExistsParameter ===
  RFC name:
 
  Description:
    Has no value; is not followed by "=".
  Example:
    Record-Route: <sip:p1.example.com;lr>
  Parts:
    accessor                reSIP type      settable
    ------------------------------------------------
    value()                 bool            yes

RFC parameters:
* data
* control
* application
* video
* isfocus
* ob
* lr
* early-only

=== IntegerParameter ===
  RFC name:
 
  Description:
    Integer
  Example:
    sip:alice@atlanta.com;maddr=239.255.255.1;ttl=15
  Parts:
    accessor                reSIP type      settable
    ------------------------------------------------
    value()                 int             yes

RFC parameters:

=== QValueParameter ===
  RFC name:
    qvalue
  Description:
    0-1 inclusive, up to three digits after decimal point.
  Example:
    Accept-Language: da, en-gb;q=0.8, en;q=0.7
  Parts:
    accessor                reSIP type      settable
    ------------------------------------------------
    value()                 QValue          yes
    qval()                  int (0-1000)    yes

RFC parameters:
* q

=== QuotedDataParameter ===
  RFC name:
    quoted-string
  Description:
    Quoted text.
  Example:
    Authorization: Digest username="bob",
                   realm="biloxi.com",
                   nonce="dcd98b7102dd2f0e8b11d0f600bfb0c093",
                   uri="sip:bob@biloxi.com",
                   qop=auth,
                   nc=00000001,
                   cnonce="0a4f113b",
                   response="6629fae49393a05397450978507c4ef1",
                   opaque="5ccc069c403ebaf9f0171e9517f40e41"
  Parts:
    accessor                reSIP type      settable
    ------------------------------------------------
    value()                 Data             yes

RFC Parameters:
* mobility
* description
* events
* priority
* methods
* schemes
* language
* type
* actor
* extensions
* +sip.instance
* pub-gruu
* temp-gruu
* cnonce
* d-ver
* domain
* expiration
* nonce
* opaque
* protocol
* realm
* response
* uri
* vendor
* model
* version
* url
* sigcomp-id

=== RportParameter ===
  RFC name:
    rport
  Description:
    May have a value or not.
  Example:
    Via: SIP/2.0/UDP whistler.gloo.net:6064;rport=6064;received=192.168.2.220;branch=z9hG4bK-kcD23-4-1
  Parts:
    accessor            reSIP type      settable
    --------------------------------------------
     port()             int             yes
     hasValue()         bool            no

RFC Parameters:
* rport

=== UInt32Parameter ===
  RFC name:
 
  Description:
    Integer
  Example:
    sip:alice@atlanta.com;maddr=239.255.255.1;ttl=15
  Parts:
    accessor                reSIP type      settable
    ------------------------------------------------
    value()                 UInt32          yes

RFC Parameters:
* reg-id
* duration
* expires
* retry-after
* ttl
* effective-by


== MethodTypes ==
* ACK
* BYE
* CANCEL
* INVITE
* NOTIFY
* OPTIONS
* REFER
* REGISTER
* SUBSCRIBE
* RESPONSE
* MESSAGE
* INFO
* PRACK
* PUBLISH
* SERVICE
* UPDATE

== Uri ==
  RFC name:
    addr-spec
  Description:
    URI
  Example:
     sip:alice:secretword@atlanta.com;transport=tcp
  Parts:
    RFC Name          accessor          reSIP type      settable                                      
    ------------------------------------------------------------                                      
    header            embedded()        SipMessage      yes                                           
    userinfo+hostport getAor()          Data            no                                            
    userinfo+host     getAorNoPort()    Data            no                                            
                      hasEmbedded()     bool            no                                            
    host              host()            Data            yes                                           
    host              opaque()          Data            yes                                           
    password          password()        Data            yes                                           
    port              port()            int             yes                                           
    userinfo          user()            Data            yes  // note: does not include user parameters
                      userParameters()  Data            yes
                      scheme()          Data            yes

=== Uri Parameters ===

A URI can have parameters. This can be confusing when a Uri is part of a NameAddr header which can also have parameters. The NameAddr parameters can be disambiguated from the Uri parameters by enclosing the Uri in angle brackets. However, in general, parameter attribution can be ambiguous. When parameters can be interpreted to belong the either a Uri or NameAddr, the Uri receives the parameters:
* maddr
* ttl,
* user
* method
* lr

The NameAddr receives any remaining parameters.

== Contents ==

  RFC name:
    message-body
  Description:
    Base class for all content types. Each derived content type defines its own
    parse, accessors and stream rendering.
  Example:
 
      --boundary42
      Content-Type: message/sip
 
      INVITE sip:bob@biloxi.com SIP/2.0
      Via: SIP/2.0/UDP pc33.atlanta.com;branch=z9hG4bKnashds8
      To: Bob <bob@biloxi.com>
      From: Alice <alice@atlanta.com>;tag=1928301774
      Call-ID: a84b4c76e66710
      CSeq: 314159 INVITE
      Max-Forwards: 70
      Date: Thu, 21 Feb 2002 13:02:03 GMT
      Contact: <sip:alice@pc33.atlanta.com>
      Content-Type: application/sdp
      Content-Length: 147
 
      v=0
      o=UserA 2890844526 2890844526 IN IP4 here.com
      s=Session SDP
      c=IN IP4 pc33.atlanta.com
      t=0 0
      m=audio 49172 RTP/AVP 0
      a=rtpmap:0 PCMU/8000
 
      --boundary42
      Content-Type: application/pkcs7-signature; name=smime.p7s
      Content-Transfer-Encoding: base64
      Content-Disposition: attachment; filename=smime.p7s;
         handling=required
 
      ghyHhHUujhJhjH77n8HHGTrfvbnj756tbB9HG4VQpfyF467GhIGfHfYT6
      4VQpfyF467GhIGfHfYT6jH77n8HHGghyHhHUujhJh756tbB9HGTrfvbnj
      n8HHGTrfvhJhjH776tbB9HG4VQbnj7567GhIGfHfYT6ghyHhHUujpfyF4
      7GhIGfHfYT64VQbnj756
 
      --boundary42-
  Parts:
    accessor                   reSIP type      settable  notes                                      
    ----------------------------------------------------------
    exists                     bool            no
    remove                     void	       no
    header		       <various>       yes 
      // shared header types 
      H_ContentType::Type& header(const H_ContentType& headerType) const; 
      H_ContentDisposition::Type& header(const H_ContentDisposition& headerType) const; 
      H_ContentTransferEncoding::Type& header(const H_ContentTransferEncoding& headerType) const; 
      H_ContentLanguages::Type& header(const H_ContentLanguages& headerType) const; 
 
      // MIME specific header types 
      H_ContentID::Type& header(const H_ContentID& headerType) const; 
      H_ContentDescription::Type& header(const H_ContentDescription& headerType) const; 
 
      int& verion() {return mVersion;} 
      int& minorVersion() {return mMinorVersion;}

=== Declaring a Contents Type ===
 class NewContents : public Contents
 {
    public:
       static const NewContents Empty;

       NewContents();
       NewContents(const Data& text);
       NewContents(HeaderFieldValue* hfv, const Mime& contentType);
       NewContents(const Data& data, const Mime& contentType);
       NewContents(const NewContents& rhs);
       virtual ~NewContents();
       NewContents& operator=(const NewContents& rhs);

       virtual Contents* clone() const;

       virtual Data getBodyData() const;

       static const Mime& getStaticType() ;

       virtual std::ostream& encodeParsed(std::ostream& str) const;
       virtual void parse(ParseBuffer& pb);

       // new content specific interfaces...

       static bool init();

    private:
       // new content specific store...
 };

=== Defining a Contents Type ===

== MultipartRelatedContents == 
== MultipartMixedContents ==
== MultipartSigned ==
== SdpContents ==
== Pkcs7Contents ==
== OctetContents ==

== SipMessage ==

SipMessage is an object-oriented representation of a message. A SipMessage can be created from the serialized form received from the wire or can be built up in an application and serialized and sent over the wire.

=== Headers ===
A detailed listing of the supported headers and their storage/parser type is [[Use_Overview#Headers|here]].

SipMessage has an array of built in headers and a list of unknown/extension headers. In either case, the header value or values are accessed with the overloaded header method and a header access token.

 std::cerr << msg->header(h_To).uri().host() << std::endl;

The header access token is also used to check for the existence of a header:
 if (msg->exists(h_Routes))
 {
    ....

The header acesss token is also used to remove a header. It is '''not''' an error to remove a header that is not present in the message.
 msg->remove(h_Warnings);

The header method will create a header value if the request header is not present in the message and the message is not const. So headers can be added to non-const messages simply by accessing the header.
 msg->header(h_To) = NameAddr("Joe <joseph@example.com>");

If the message is const, accessing a header that is not present in the message will raise a SipMessage::Exception. Often, a SIP element will check if the header exists before accessing it rather than handle the exception.

Some headers have multiple values. The values of a multi-valued header are maintained in a container class named after the type contained. For example, msg->header(h_Contacts) returns a reference to NameAddrs. The containers have STL container syntax.
 for (NameAddrs::const_iterator i = msg->header(h_Contacts).begin(); i != msg->header(h_Contacts.end(); ++i)
 {
     const NameAddr& na = *i;
     ...;

Multi-valued header values correspond to comma separated values with one header or multiple header lines each with their own header. When serialized to the wire, multiple values are emitted comma separated.

=== Contents ===
reSIP represents a message body as a derived Content instance. The contents instance associated with the SipMessage is accessible:
 SdpContents* sdp = dynamic_cast<SdpContents*>(msg->getContents());

SipMessage also acts somewhat like an auto_ptr<Contents>. SipMessage supports releaseContents() and
 std::auto_ptr<Contents> contents(new SdpContents));
 // populate the sdp... then set into message
 msg->setContents(contents);

The setContents that takes a Contents* copies the contents through the pointer before assigning it to the SipMessage.

=== Other Interfaces ===
SipMessage can deterine if it is a request:
 if (msg->isRequest())
 {
     ...

SipMessage can determine if it is a response:
 if (msg->isResponse())
 {
     ...

A message can be neither a request or a response if it is locally created (as opposed to being deserialzed from the wire) and has neither a request nor status line.

== New Content Type ==

== Extension Header == 

SIP is an open specification. Elements may add headers that are not generally known.
Extension headers are always of type StringCategory and are multiple valued but not comma separated. Extension headers may have parameters, however, not all stacks will consider semi-colons in extension headers significant, so extension header parameters may cause interop problems.

Extension headers are declared, for example:
 static const resip::ExtensionHeader h_XFoos("X-Foo");

They are used similarly to built-in headers; the h_XFoos declared above is a header access token.
 msg->header(h_XFoos).push_back(StringCategory("value"));

== Extension parameters ==

SIP is an open specification. Elements may add parameters that are not generally known. Extension parameters are always of type Data. An extension parameter may not have a value; that is, it can act as an exists parameter. An extension parameter may occur on any header including an extension header.

Extension parameters are declared, for example: 
 static const resip::ExtensionParameter p_xstid("x-stid");

Extension parameters are be used like other parameters:
 msg->header(h_To).param(p_xstid) = "2134";


== Header Access Via Strings ==

Sometimes it is desirable to access SIP header information using strings instead of using the header type objects discussed above.  This is especially useful when wanting to make behavior externally configurable (ie. a datastore or configuration file).  For example:  If header X contains some string Y, then reject a request - where X and Y are runtime configurable parameters and not known at compilation time.

Sample Code:
   // Check to see if it is a standard header
   Headers::Type headerType = Headers::getType(headerName.c_str(), headerName.size());
   if(headerType != Headers::UNKNOWN)
   {
      Data headerData;
      const HeaderFieldValueList* hfv = msg.getRawHeader(headerType);
      for(HeaderFieldValueList::const_iterator it = hfv->begin(); it != hfv->end(); it++)
      {
         it->toShareData(headerData);
         // Do something with headerData.....
      }
   }
   else // Check if custom header
   {
      ExtensionHeader exHeader(headerName);
      if(msg.exists(exHeader))
      {
         const StringCategories& exHeaders = msg.header(exHeader);
         for(StringCategories::const_iterator it = exHeaders.begin(); it != exHeaders.end(); it++)
         {
            // Do something with it->value()
         }
      }
   }
