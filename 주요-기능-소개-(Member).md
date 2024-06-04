# 📌 Member
### ✔️ 회원가입
- 이름, 나이, 이메일을 입력
- 입력한 이메일로 인증코드를 생성하여 메일 발송
- 코드 기입란에 입력한 코드가 메일로 전송된 코드와 일치하는지 확인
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
    <summary>MemberForm</summary>

```ruby
class MemberForm {

    @NotEmpty(message = "이름을 입력해주세요.")
    var name : String = ""

    @NotEmpty(message = "이메일을 입력해주세요.")
    var email : String = ""

    @NotNull(message = "나이를 입력해주세요")
    var age : Int? = 0

    @NotEmpty(message = "비밀번호를 입력해주세요")
    var password : String = ""

    @NotEmpty(message = "비밀번호 확인은 필수입니다")
    var confirmPassword : String = ""

    override fun toString(): String {
        return "MemberForm(name='$name', email='$email', age=$age, password='$password', confirmPassword='$confirmPassword')"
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

### 📷 View
<details>
    <summary>Image</summary>

![회원가입](https://github.com/minsuk-ko/Movie_Ticketing/assets/95620231/aede8d19-9fea-40f0-8730-494f25790f1c)

![회원가입완료](https://github.com/minsuk-ko/Movie_Ticketing/assets/95620231/908334a9-258d-4bf5-be77-6a4ffb48fc46)
</details>

***
### ✔️ 비밀번호 변경
- 로그인을 했을 때 마이페이지로 이동할 수 있다
- 로그인 시 생성되는 Session 정보를 토대로 회원 정보를 가져옴
- 비밀번호 변경은 마이페이지에서 가능

### 💻 code
<details>
    <summary>MemberController</summary>

```ruby
class MemberController(

    private val memberService: MemberService,
    private val memberRepository: MemberRepository,
    private val passwordEncoder: PasswordEncoder,
    private val userDetailsService: CustomUserDetailsService
) {
    @PostMapping("/update-password")
    fun changePw(auth: Authentication,@RequestParam password:String) :String {

        // RequestParam 을이용해서 form태그에서 제출한 것중 name이 password인것을 가져옴
        // 패스워드 변수에 저장되어있기에 업데이트 하거나 저장하면될듯
        // UserDetails를 바로 파라미터로 받고 하려고했는데 UserDetails는 인터페이스여서 불가
        // principal은 userdetails를 구현한 객체!!
        val newPw = passwordEncoder.encode(password)
        val userDetails = auth.principal as UserDetails
        val email = userDetails.username
        val member = memberRepository.findByEmail(email)
            .orElseThrow()
        println("이메일로 멤버 찾기")
        memberRepository.updatePassword(member.id,newPw)
        println("비밀번호 업데이트 완료")

        /**
         * return "mypage1"
         * return으로 할 경우 뷰를 직접 반환하는데 폼 제출이 재실행 될 수도 있음
         * 즉 동일한 데이터로 여러번 비밀번호 고침이나 그런게  실행될 수 있음
         * redirect로 할 경우 폼제출과 관련된 데이터는 리디렉션 과정에서 사라지므로
         * 사용자가 새로고침해도 폼 제출이 다시 발생하지 않음
         * 그래서 데이터 변경이나 그런걸 처리한 후에는 redirect로
         */

        return "redirect:/mypage1"
    }
}

```

</details>

### 📷 View
<details>
    <summary>gif</summary>

![change_pw](https://github.com/minsuk-ko/Movie_Ticketing/assets/95620231/244f0ef4-4647-4820-af2e-e230356166e4)
</details>

***
### ✔️ 회원 탈퇴
- 비밀번호를 입력하면 DB에 저장된 비밀번호와 비교 후 일치 시 회원탈퇴
- 회원탈퇴 후 메인 페이지로 이동한다. 

### 💻 code
<details>
    <summary>MemberController</summary>

```ruby
class MemberController(

    private val memberService: MemberService,
    private val memberRepository: MemberRepository,
    private val passwordEncoder: PasswordEncoder,
    private val userDetailsService: CustomUserDetailsService
) {
    @PostMapping("delete-member")
    fun delete(@RequestParam password: String, auth: Authentication):String{
        val userDetails =auth.principal as UserDetails
        val email = userDetails.username
        val member = memberRepository.findByEmail(email)
            .orElseThrow()
        // 비밀번호 확인
        if (!passwordEncoder.matches(password, member.password)) {
            // 비밀번호가 일치하지 않는 경우
            // 다시 본래페이지로
            return "redirect:/mypage1"
        }

        memberRepository.deleteById(member.id)
        // Spring Security 세션 정보 클리어
        // 세션이 로그인한 사용자의 상세정보,권한등등을 지워서 로그아웃
        SecurityContextHolder.clearContext()

        return "redirect:/logout"
    }
}

```

</details>

### 📷 View
<details>
    <summary>gif</summary>

![delete_member](https://github.com/minsuk-ko/Movie_Ticketing/assets/95620231/d48f9686-c33b-4a05-9a47-f3037d97f850)
</details>