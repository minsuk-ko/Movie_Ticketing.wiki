# 📌 Member
### ✔️ 회원가입
- 이름과 이메일을 입력
- 비밀번호와 비밀번호 확인이 일치한 것을 확인 후 입력한 정보를 DB에 저장
- 회원가입 완료 후 redirect:/joinComplete 을 통해 회원가입 완료 페이지로 이동

### 💻 code
<details>
    <summary>MemberController</summary>

```ruby
@Controller
class MemberController(
    private val memberService: MemberService,
    private val memberRepository: MemberRepository,
    private val passwordEncoder: PasswordEncoder,
    private val userDetailsService: CustomUserDetailsService
) {
    @PostMapping("/addmember") //따로 페이지 안만들어도 됨.
    fun create(@Valid form: MemberForm, result: BindingResult,redirectAttributes: RedirectAttributes, request: HttpServletRequest): String {
        println(form)

        if (result.hasErrors()) {
            return "redirect:/join";
        }
        println(form)
        if (form.password != form.confirmPassword) {
            result.rejectValue(
                "confirmPassword", "passwordInCorrect",
                "패스워드가 일치하지 않습니다."
            )
            return "redirect:/join";
        }

        val hashpassword = passwordEncoder.encode(form.password)
        // member 객체 생성
        val member = Member().apply {
            name = form.name
            age = form.age
            email = form.email
            password = hashpassword
        }
        memberService.join(member)
        redirectAttributes.addFlashAttribute("member", member)  // Redirect 후에도 데이터 유지
        //redirectAttributes.addFlashAttribute() : 데이터를 Flash attribute로 저장하여 리다이렉트 후에도 일회성으로 데이터를 사용할 수 있게 한다.

        val userDetails = userDetailsService.loadUserByUsername(member.email!!)
        //Username~~~ 토큰은 (principal,credentials,authorities) 이렇게 값을 넣어야함
        //principal = userdetails 객체로 사용자 정보
        //credentials = 주로 사용자의 비번을 의미= 메모리에 비번 보관 피하기위해 null로 설정
        //authorities = 사용자가 가진권한( ex :일반유저 or admin)
        val authentication = UsernamePasswordAuthenticationToken(userDetails, null, userDetails.authorities)
        println(authentication.name)
        SecurityContextHolder.getContext().authentication = authentication
        //현재 실행중인 스레드에서만 인증된 상태 => 요청이 종료되면 사라짐
        //아마 return 리디렉션하면서 스레드가 종료되므로 로그아웃이 됐을 거임(인증이 사라졌기에)
        // 그래서 이요청을 유지시키기위해 현재의 context를 http세션에 저장해서 리디렉션해도 로그인 유지되게함
        // 명시적으로 세션에 SecurityContext 저장
        // 시큐리티에서 원래 로그인하면 자동으로하는데 우리가 자동로그인 구현하기위해서 하나하나 수동으로 정의한 것 
        val session = request.getSession(true)
        session.setAttribute(HttpSessionSecurityContextRepository.SPRING_SECURITY_CONTEXT_KEY, SecurityContextHolder.getContext())

        return "redirect:/joinComplete"
    }
}
```

</details>
<details>
    <summary>MemberService</summary>

```ruby
@Service
@Transactional
class MemberService(var memberRepository: MemberRepository){

    /**
     * 회원가입
     */
    fun join(member: Member): Int{
        memberRepository.save(member)
        return member.id
    }
}
```

</details>

### ✔️ 비밀번호 변경
- 로그인을 했을 때 마이페이지로 이동할 수 있다
- 로그인 시 생성되는 Session 정보를 토대로 회원 정보를 가져옴
- 비밀번호 변경은 마이페이지에서 가능

### 💻 code

***
### ✔️ 회원 탈퇴
- 비밀번호를 입력하면 DB에 저장된 비밀번호와 비교 후 일치 시 회원탈

### 💻 code